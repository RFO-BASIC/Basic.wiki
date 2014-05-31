### Table of Contents

[Introduction](#introduction)<br>
[A word of caution](#a-word-of-caution)<br>
[Let's get started](#lets-get-started)<br>
[The traditional way](#the-traditional-way)<br>
[Nested command groups - the traditional way](#nested-command-groups---the-traditional-way)<br>
[The formatter](the-formatter)<br>
[Nested command groups - the Java way](#nested-command-groups---the-java-way)<br>
[Command execution functions - Overview](#command-execution-functions---overview)<br>
[Return value (error management)](#return-value-error-management)<br>
[Parsing the command line (parameter management)](#parsing-the-command-line-parameter-management)<br>
[Command execution (state and resource management)](#command-execution-state-and-resource-management)<br>

### Introduction

It is not difficult to add a command to the BASIC! interpreter. However, if your command does something useful, it probably uses some resources. Sometimes, managing the resources is more difficult than adding the command.

This presentation will start with simple commands that do not open Android resources. Later it will cover more complex cases.

[TODO: This presentation describes how to add a command. It does not (yet!) describe how to add a built-in function.]

[TODO: Insert description of how BASIC! starts. Basic starts either the Editor or the interpreter. The Editor can run a program by starting the interpreter.]

[TODO: Insert description of how the BASIC! program is loaded into the Basic.lines ArrayList and the Run Activity is launched. Run starts the interpreter Thread, which first runs PreScan() and then RunLoop(). For each line of the program, RunLoop() extracts a command keyword and invokes a Run method that executes the command.]

[Summary: The Run Activity is both the framework that provides context for the interpreter and the Console by which the interpreter communicates to the user. The Run Activity creates a separate thread for the interpreter. That is, it creates an instance (theBackground) of an inner class (Background) that extends Thread, then invokes the Thread.start() method to start the interpreter running.]

### A word of caution

There are several forum discussions (TODO: provide links) about when and whether to add commands. Please remember: commands are not free. Every command costs something.

* Speed: The command list search is linear. Adding commands makes the average search time longer.
* Bloat: The code for each command makes BASIC! bigger, both the installable APK and the installed footprint.
* Manual: De Re BASIC! gets bigger, too. Since we still do not have a "start-up guide", a new user is faced with a 170-page book.
* Complexity: Again, consider the new user, trying to learn all of those commands. Consider also that it is difficult to use variables that start with keywords. Your new command may break somebody's code.

If, in spite of the cost, you still want to add a command, read on.

### Let's get started

To add even the simplest command to BASIC!, you must do these four things:

1. Define a command keyword
2. Make the keyword available to the code formatter
3. Code a way for the interpreter to associate the keyword with a command execution function
4. Write the command execution function

### The traditional way

This approach is "manual", in the sense that you must do all the bookkeeping yourself. In a later section, I will describe a more "automatic" approach that uses Java function objects.

In Paul's original design:

1. Each keyword is defined as a String constant with an associated int constant. The interpreter uses the String constant to find command keywords in the program text.
2. The String constant is also used by the Format class to identify command keywords in the Editor text.
3. The int constant is used in a gigantic switch in the `StatementExecuter()` method invoked by `RunLoop()` to select and run ...
4. ... an execution function for the command corresponding to the keyword.

Most keywords are defined in the top-level keyword array:
````
public static final String BasicKeyWords[] = {
   "rem", "dim", "let", ...
}
````
Notice that all of the keywords are lower-case. The PreScan() forces all unquoted program text to lower-case to make keyword matching faster.

The int constants are defined individually:
````
private static final int BKWrem  = 0;
private static final int BKWdim  = 1;
private static final int BKWlet  = 2;
````
Cases in the switch statement take the form:
````
case BKWlet:
  if (!executeLET()) { SyntaxError(); return false; }
  break;
````

[TODO: naming conventions for command keywords, BKW constants, and command function names. For now: it's pretty simple, folks, just copy what you see. But please do be careful with command names: **keywords are forever**. Once released they become canon.]

Note: the `BasicKeyWords[]` array, the int constants, and the execution functions are all members of the Run class, not the Background class. `StatementExecuter()` and its grand switch are in Background. Since Background is an inner class of Run, it has access to Run's members.

The the keyword search order is dictated by the order of the strings in the `BasicKeyWords[]` array. The int constants also have a natural numerical order. By convention, the array and the int constants are kept in the same order. Where keywords have been removed, there is both a blank String and a dummy int. The int constant could be used as in index into the String array. It is not currently used that way, but the design allows it. Please make every effort to honor this convention.

For example, one line of the BasicKeyWords[] initializer reads:

    "sql.", " ", "gr.", "pause",

The corresponding section of keyword definitions is:

    private static final int BKWsql = 31;
    private static final int BKWnull32 = 32;
    private static final int BKWgr = 33;
    private static final int BKWpause = 34;

If you want to add a single command that is not related to any other command, this would be a good place to put it. However, if your new command is related to an existing command, you may wish to make a hole for it by moving another existing command and assigning it a new int constant value.

If you want to add a group of related commands, you must decide where you want to put it. You have several options:

* Look for a group of adjacent null keywords large enough to accommodate the group.
* Move existing commands to make a space large enough for the group.
* Put your group at the end of the command list.
* Consider handling your command group with a nested command list.

The last option is preferred. It is more work to set up, but it lets BASIC! run a little faster.

### Nested command groups - the traditional way

The BASIC! command set is actually built in a hierarchical structure. The parser attempts to match the beginning of the command line to each keyword found in the BasicKeyWords[] array. Most of the keywords in the array are complete commands, like "print" or "text.open". Some of them are only partial commands.

Look again at the sample line of BasicKeyWords[] elements:

    "sql.", " ", "gr.", "pause",

Two of them are partial commands: "sql." and "gr.". Each of these is the entry point into a nested command group.

The switch in `StatementExecuter()` uses a keyword constant to invoke a command execution function for a keyword. The keyword constant for the "gr." prefix is `BKWgr`. Looking at the switch:
````
case BKWgr:
  if (!executeGR()) { SyntaxError(); return false; }
````
However, `executeGR()` is not a command execution function. It is the next layer in the hierarchical command keyword parsing process. It looks at the next section of the command line, after the "gr.", and attempts to match it to another keyword list. If no GR command is found, it returns a syntax error -- a program line that starts with "gr." must contain a valid GR command.

It looks just like the top-level keyword processing. At the top level, `StatementExecuter()` calls `GetKeyWord()` to search the `BasicKeyWords[]` array, then executes a switch to invoke a command execution function. At this level, `executeGR()` calls `GetGRKeyWord()` to search the `GR_KW[]` array, then executes a switch on the keyword constant value to invoke the command execution function for a specific graphics command.

The `GR_KW[]` keyword String array and the int keyword constants, all prefixed with "gr_", are defined with the other graphics variables in the "Graphics Declarations" section.[*] Note that `GR_KW[]` is declared `public static final` -- the keywords are constants that must be accessible from Format.java. More on that later.

[*]Almost all of the "global" variables are defined at the top of Run.java. (Note: BASIC! is written in an object-oriented language but with a procedural mind-set. It sometimes make more sense to talk about it in procedural terms than OOP terms. The Run member fields provide context and state for the interpreter. Far too many of them are public static fields -- class variables -- making them accessible to other classes, including other instances of BASIC!, so more-or-less "global".) These variables are usually collected by command or by command group. So, for example, there is a section labeled "Graphics Declarations".[]

You must implement the same four parts as for top-level commands:

1. Define a command keyword - for a group you must define a new keyword String array, like `GR_KW[]`.
2. Make the keyword available to the code formatter - when you define a new keyword array, you must add code to Format.java so the formatter can identify the keywords. See below, "**The formatter**".
3. Code a way for the interpreter to associate the keyword with a command execution function - this is the group execution function, like `executeGR()`, that searches the keyword String array and switches on the keyword constant value to run the command.
4. Write the command execution function - for a group you write multiple functions. The group execution function invokes a separate command execution function for each command in the group.

Another interesting feature of `executeGR()` is that it performs an error check that is common to all graphics commands. You can't run any graphics command until you have run GR.Open. `executeGR()` verifies that you have done things in the right order. This is another benefit of processing command groups separately from the other commands.

You can study the code and duplicate it for your own command group, if that's what you want to do. Some time ago I introduced an alternative approach using Java function objects (functors). I recommend this approach for any new command groups you want to add. It is described below, see "**Nested command groups - the Java way**".

### The formatter

The formatter is a separate Activity launched from the Editor. Its code is in the file Format.java. The method `StartOfLineKW()` must have access to all of the keyword String values. It already knows about `BasicKeyWords[]`, so when you add a top-level command keyword, you don't have to do anything to the formatter.

For a new command group, you must define a new keyword array, and you must inform `StartOfLineKw()` in Format.java. Inside that method, there is a block that starts with `if (kw.endsWith("."))`. A command group prefix must always end with ".". Inside the block, there is a sub-block for each group's keyword array. For example, for `GR_KW[]`, you find:
````
else if (kw.equals("gr."))
  actualLine = ExpandedKeyWord(Run.GR_KW, lcLine, actualLine, start);
````
Copy these two lines, substituting your command prefix and your keyword array. Order is not important, but it is polite to try to keep the groups in the same order in both Run.java and Format.java.

### Nested command groups - the Java way

The traditional, procedurally-oriented, approach to mapping keyword strings to int keyword constants requires you, the programmer, to keep track of the constant values. If you wanted to insert a command between two others, you would have to renumber all of the following commands -- in practice, that means you never insert commands. Even shuffling a few commands to make room for a group requires reassigning constant values. You don't really care what the values are, so you would prefer to have the compiler do the tracking.

One way to do this in Java is to build a table that associates keyword String constants with function objects. Near the top of the Run class, you can find an nested static class called `Command`; right below it is the method `executeCommand(Command[], String)`.

For a command group, you create a table that maps keyword strings to `Command` objects. Each `Command` object has a `run()` method. When you create the table, you populate it with anonymous `Command` objects whose `run()` methods execute your command execution functions. The `executeCommand()` method searches your table; if it matches the command line to one of your keywords, it runs the corresponding `Command.run()` method.

Sounds awful, right? It's not. I am gradually switching existing command groups to use this approach, and I recently created a new group for the "FILE." commands. You can use the "FILE." command group as an example you can copy for your own command groups.

Up in the variable definitions, there is a "File commands" section:
````
public static final String file_KW[] = {
  "delete", "size", "dir", "mkdir",
  "rename", "root", "exists", "type"
};
private final Command[] file_cmd = new Command[] {
  new Command("delete") { public boolean run() { return executeDELETE(); } },
  new Command("size")   { public boolean run() { return executeFILE_SIZE(); } },
  // etc. ...
  new Command("type")   { public boolean run() { return executeFILE_TYPE(); } }
};
````
The first thing to notice is that you still have to declare a keyword array. This is solely for use by the formatter. It is redundant, and at some point in the future we will remove all of the keyword arrays, instead generating them on-demand from the `Command[]` tables.

The second thing to notice is that the command keywords are arguments to the `new Command(String)`.

The third thing is that there are no int keyword constants. Mission accomplished. The command execution function is mapped directly to the keyword String, inside the `Command` object.

You still have to find and run the "file." group execution function. Remember that "file." is still in `BasicKeyWords[]` -- I haven't converted that to a functor table (yet!). So there is a keyword constant for it, used in `StatementExecuter()`:
````
private static final int BKWfile = 30;
...
case BKWfile:
  if (!executeFILE()) { SyntaxError(); return false; }
````
And `executeFILE()` looks like this:
````
private boolean executeFILE() {
  return executeCommand(file_cmd, "File");
}
````
That's it -- that's the whole thing. Compare it to `executeGR()`, described above. Once the `Command[]` table is defined, all of the work to use it is encapsulated in `executeCommand()`.

One more time, here are your four steps:

1. Define a command keyword - in the `Command[]` table entries, like `file_cmd`.
2. Make the keyword available to the code formatter - in a keyword array, like `file_KW[]` (and this will be removed some day)
3. Code a way for the interpreter to associate the keyword with a command execution function - this is the group execution function, like `executeFILE()`, that passes the `Command` table to `executeCommand()`.
4. Write the command execution function - for a group you write multiple functions. The group execution function invokes a separate command execution function for each command in the group.

### Command execution functions - Overview

Now you have all of the code in place to invoke your command execution function when the parser finds your command keyword. The next topic is how to write a command execution function. This is a Run member method that parses the command line to read command parameters, then operates on the parameters, the BASIC! state, and the Android system in some way that defines the functionality of the command.

This is a complex topic. The Run class defines a number of helper methods to make command line management easier. "Global" resources must be managed carefully: initialized properly, prevented from interfering with other commands, and released when your program completes -- or if BASIC! crashes.

Command execution functions are as different as the commands they implement, but they are all variations on a simple theme:

1. All command execution functions are private methods of the Run class that return a boolean value.
2. A few have parameters, but most have none. There are no rules governing use of method parameters[*].
3. Almost all parse the program line for command parameters (not the same as the method parameters).
4. All "do something", whatever the BASIC! command is supposed to do.

[*]Typically, a parameter is used when two or more keywords perform very similar functions. The `StatementExecuter()` switch calls the same command execution function with different argument values to differentiate the commands. For example, both SU and SYSTEM invoke `executeSU(boolean)`, but for SU the argument is `true` and for SYSTEM it is `false`.[]

### Return value (error management)

Every command execution function returns a boolean value:
* `true` means the command interpreter should continue to the next statement.
* `false` indicates an error condition that will normally stop the command interpreter.

A `true` return value does not necessarily mean there was no error. Some errors are reported to the program so the program can decide what to do. For example, most functions that can get a "File Not Found" exception report the condition in a variable and then return `true`.

A `false` return value does not necessarily stop the program. An `OnError:` trap may be able to clear the error condition and allow the interpreter to continue running.

If the command execution function returns `false`, the error condition *must* be reported by a call to one of the `RunTimeError()` methods. This sets the "global" SyntaxError flag and sets up the error message to be displayed on the Console when the program exits. It also sets up the pointers the Editor will use to highlight the error in the program text. The required call is usually made in one of three ways:

* The command execution function calls one of the `RunTimeError()` methods. `RunTimeError(String...)` takes a String or String array that becomes the first part of the error message. `RunTimeError(Exception)` gets a String from the Exception.
* The command execution function calls `SyntaxError()`. This method calls `RunTimeError(String...)` with the generic message string "Syntax Error".
* The command execution function does nothing; it simply returns `false`. Then `StatementExecuter()` calls `SyntaxError()`.

If you pass a String array to `RunTimeError(String...)`, the entire array will be displayed on the Console. However, only the first element (the first line of the error message) will be reported by BASIC!'s GETERROR$() function.

The `SyntaxError()` method may be called more than once. It will not repeat the "Syntax Error" message.

As a convenience, the `RunTimeError()` methods return `false`. It is a common idiom in the command execution functions to use this one-line shorthand form:

    if (error) { return RunTimeError("message"); }

After reading any parameters from the program line, your command execution function should invoke the `checkEOL()` method. If there is anything on the program line after the last parameter, this method returns `false`, indicating a syntax error. There are still a few command execution functions that do not do this; in almost every case the `checkEOL()` call should be added.

Whenever possible, it is recommended that you do all syntax error checks before doing any parameter validity checks. You should not change the state of the BASIC! program or the Android device before all error conditions have been checked. (You may see state changes in some error cases in existing code. The assumption may be that such changes are irrelevant because the program is going to exit. This is Bad Form and should be avoided whenever possible. You almost never know when an enterprising programmer is going to find a way to trap your error, allowing the program to continue to run.)

All command execution functions return a boolean that has meaning to the interpreter, not to the program it is interpreting. If a command execution function must return a result, it does so by placing a value into a variable given as one of its arguments.

### Parsing the command line (parameter management)

[TODO: when there is a section describing `lines`, `ExecutingLineIndex`, `ExecutingLineBuffer`, and `LineIndex`, link to it, and modify this section accordingly.]

SUMMARY:
* `lines` in an ArrayList that contains all of the text of the BASIC! program.
* `ExecutingLineIndex` is an index into `lines` that specifies which line the interpreter is running. 
* `ExecutingLineBuffer` is a copy of `lines[ExecutingLineIndex]`; all parsing takes place in this copy.
* `LineIndex` is an index into `ExecutingLineBuffer` that specifies where on the line the parser is looking.

`lines` is "global"; it is a public static member of the Basic class. The others are private fields of Run.

The process of parsing the command line consists of examining the text in `ExecutingLineBuffer`, using `LineIndex` to keep track of where you are. Some command execution functions manipulate these variables directly, but the code is usually cleaner if you use helper methods. Parsing is too complex to have helpers for every possible operation, but there are methods to help with the most common operations.

Every line of a BASIC! program that is not a label starts with a command; either the beginning of the line is a command keyword or the line is an implicit LET command. The `StatementExecuter()` switch starts the appropriate command execution function with `LineIndex` pointing to the character after the end of the keyword.

Every command keyword is followed by zero or more command arguments. After a command execution function has parsed all of its arguments, it should usually check for end-of-line. Every line ends with a DOS-style newline (CR/LF); this condition is enforced by the program loader when it puts the program text in the `Basic.lines` ArrayList.

Each command execution function dictates the number and format of its own arguments. There are few absolute rules governing the type or order of the arguments, when an argument is required or optional or positional, or anything else. However, it is good to try to conform to the style of existing commands, where such style is perceivable. The more consistent the language is, the easier it will be for programmers to learn and remember it.

A few commands, such as some of the SQL operations, have specialized format requirements for its arguments, parsed and enforced by the command execution function. However, almost every command argument is either a variable or an expression. An expression is a constant, a variable[*], or some combination of either or both along with operators. An expression is processed to yield a value, either a number or a string.

[*]An argument that looks like a variable may in fact be an expression. If the command execution function expects an expression, it invokes an expression parser. The parser finds the variable and returns its value.[]

An expression is normally used for input: it provides a value to a command use in an operation. A variable is normally used for output: it provides the command with a place to put the result of an operation.

The command execution function looks for arguments by calling a variable parser or an expression parser. When variable or expression parsing is complete, the parser returns with `LineIndex` pointing to the character after the end of the variable or expression. The command execution function immediately looks for a separator or terminator. It does *not* look for another argument without first finding a separator.

Please be sure you understand that. First, you look for an argument, then you verify that there is a separator or terminator after the argument. The separator or terminator is *not* part of the expression.

Command arguments are almost always separated by commas. Arguments of PRINT and PRINT-like commands (for example, BYTE.WRITE.BUFFER) may be separated by semicolons, but semicolons may also be terminators.

Terminators are harder to describe than separators, because you always have to know what the terminator is terminating. Actually, the "terminator" tells your command execution function what to do next. There are several different kinds of terminators:
* EOL: always terminates the command line. There is nothing after an EOL. Parsing is complete. The command execution function verifies that the command syntax allows EOL at that point, and goes on to do what the command is supposed to do.
* Semicolon: only allowed in PRINT-like commands. A semicolon tells the command execution function to look for another argument. If there is another argument, the semicolon is a separator. If not, it terminates the line and the command.
* Keyword: only allowed in certain commands, such as IF and FOR. If an argument is followed by a keyword, the keyword gives the command execution function specific instructions. STEP tells FOR that to expect an optional argument. THEN tells IF to recursively invoke the command interpreter.
* Right parenthesis: terminates a list opened by a left parenthesis. Usually, the list consists of the arguments of a function call.
* Right bracket: terminates a list opened by a left bracket. Usually, the list specifies the index or indices of an array element.
* [TODO: is this list complete?]

Comment-markers ('%' and '!') and line-continuation operators ('~') are not seen in command execution functions.

There are two levels of parsing help. Low-level functions examine or operate directly on characters in the line buffer. High-level functions operate on command parameters or groups of parameters, using low-level functions to do their work.

### Command line parsing: variables

Originally, almost all variable parsing was done by a single function called `getVar()`. While this simplified argument parsing, it imposed restrictions that made some operations impossible. Now there is a whole family of primitive functions derived from the original `getVar()`.

The "top-half" methods `parseVar()`, `searchVar()`, and `getVarAndType()` find a variable on the command line and search the variable list, setting "globals" to indicate what they found. They do not create a new variable or return the value of an old one. The "bottom-half" methods `getVarValue()`, `createNewVar()`, and `createNewScalar()` can create a new variable or return the value of an old one[*] (including the value of an array element, by calling `GetArrayValue()`).

[*]These methods do not really return the value of a variable. They set "globals" that caller can use to locate the variable and write or read its value.[TODO: explain all of the globals set by the variable parsers][]

These primitives may be considered low-level helper functions. They are rarely called from command execution functions to handle special cases, usually involving arrays. The low-level functions are combined in various ways in high-level helper functions that command execution functions use to create and find variables [TODO: what does each of these do with `LineIndex`?]:
* `getVar()` - exactly the same as the original `getVar()`, but implemented as calls to the primitive methods.
* `getNVar()` and `getSVar()`: like `getVar()`, but they return `false` if they do not find a variable of the correct type.
* `getArrayVarForWrite()`: requires a new array name, undimensioned (empty brackets, "[]"), setting runtime errors if any required condition is not met. One form takes a type parameter (`true` if numeric is required). Finds the name but does *not* create an entry in the variable list.
* `getArrayVarForRead()`: requires an existing array name, setting runtime errors if any required condition is not met.
* `getNewFNVar()`: requires a new user-defined function name, setting a runtime error if it finds an existing user-defined function name.

There are too many possible combinations to have helpers for all possibilities. For example, `executeDIM()` requires the name of an array that does not already exist, but it requires dimensions in the brackets. `executeSELECT()` requires a variable name that is either an existing array name, with empty brackets, or a numeric scalar (a LIST index). For these special one-time cases, the command execution functions call `getVar()` primitives directly.

If you must write a command execution function with special requirements for its variables, you can either call the primitives directly or write a new helper. Either way, be careful. The `getVar()` primitives are very brittle. They are laced with special-case code, such as checks for user-defined function names in places you probably would not expect them, which you might omit or delete accidentally.

In *very* rare cases you may need to refactor the existing primitives. If you touch these methods, be *very* careful, and test, test, test!!! (But if you can find a way to make them less fragile, go for it!)

If an argument is a variable, it is probably intended to receive a value resulting from an operation. The command execution function must write the value into the variable. To understand how this is done, you must know how BASIC! stores variables. [TODO: is this explanation one of the earlier TODOs? If not, it should be.]

[NOTE: This is subject to change. I am in the process of replacing VarNames and VarIndex with a hash map.]

Variables are stored in lists. Variables are created at runtime -- the first time the interpreter sees a variable name, a variable of the correct name and type is created. As each variable is created, information about it is put on the relevant lists. Variables are referred to by their list indices: incrementing integers in chronological order.
* `NumericVarValues`: a list of Double references. The Double objects contain the current values of *all* of the program's numeric variables. A numeric scalar is stored as a single element on this list. A numeric array is stored as a sequence of elements on this list.
* `StringVarValues`: a list of String references. The String objects contain the current values of *all* of the program's string variables. A string scalar is stored as a single element on this list. An array of strings is stored as a sequence of elements on this list.
* `ArrayTable`: a list of Bundle references. A Bundle object contains information about an array, including its dimensions, its starting point in `NumericVarValues` or `StringVarValues`, and its length (not its name or type).
* `FunctionTable`: a list of Bundle references. A Bundle object contains information about a user-defined function.
* `theLists`, `theListsType`, `theBundles`, `theStacks`, `theBundles`: these Java lists contain actual Java data structure objects representing BASIC! data structures, along with type information when needed.

I've saved the two most important lists for last. `VarNames` is straightforward. `VarIndex` is tricky.
* `VarNames`: a list of String references. The String objects contain the names of *all* of the variables created while executing the program. This includes numeric and string scalars, numeric and string arrays, and user-defined functions. It does *not* include lists, bundles, or stacks, which do not have names.
* `VarIndex`: a list of Integer references. Each Integer object contains an index into one of the other lists: `NumericVarValues`, `StringVarValues`, `ArrayTable`, or `FunctionTable`. Which list is determined solely by the type of the variable name.

`VarNames` and `VarIndex` are parallel. the `searchVar()` method searches for a variable name in `VarNames`. The index of the name in `VarNames` is also the index of the index in `VarIndex`.

Example:

    a = 5;
    b = 6;
    a$ = "abc"
    ARRAY.LOAD a$[], "no", "pq", "rs"
    b$ = "def"

    NumericVarValues contains { 5, 6 }
    StringVarValues contains { "abc", "no", "pq", "rs", "def" }
    ArrayTable contains one Bundle: a 1D array, starts at StringVarValues index 1, length is 3
    VarNames contains { "a", "b", "a$", "a$[", "b$" }
    VarIndex contains { 0,   1,   0,    0,     4 }

To execute the line `c$ = b$`, `executeLet()` calls `getVar()` to create a new variable name "c$". The name goes in as `VarNames` element 6, the value (intialized to 0) as `StringVarValues` element 5, and `VarIndex` element 6 is set to 5. The part `executeLet()` needs is the index into the value list, `StringVarValues`. One of the `getVar$()` primitives (`createNewScalar()`) supplies that by setting the "global" `theValueIndex` to 5. `executeLet()` saves that value in a local variable, `AssignToVarNumber`. (This is a bad name, it should not refer to `VarNumber` but to `theValueIndex`. It is historical, it probably comes from older code that read: `AssignToVarNumber = VarIndex.get(VarNumber);`.)

Next, `executeLet()` finds the "=" and knows it needs to evaluate everything after the "=" as a string expression, so it calls the helper `getStringArg()`.

The helper calls the string expression parser `evalStringExpression()`, which eventually calls the low-level variable parsing primitives. `parseVar()` finds the string "b$" and sets the flags:

    VarIsNumeric = false; VarIsArray = false; VarIsFunction = false;
    LineIndex = 5; // one past "b$" in the line as seen by the parser: "c$=b$\n"

Then `searchVar()` searches `VarNames` and finds "b$" at index 4:
    VarIsNew = false; VarNmber = 4;
    theValueIndex = VarIndex.get(4); // sets theValueIndex to VarIndex element 4

Given these "global" values:
* if you want the variable name, use `VarNames.get(VarNumber)`
* if you want the variable value, use `StringVarValues.get(VarIndex.get(theValueIndex))`
* if you want to write the variable, use `StringVarValues.set(theValueIndex, newValue)`

Of course, `executeLET()` doesn't care about all that. It called `getStringArg()`, which leaves the expression value in the "global" `StringConstant`. It is holding the value index of "c$" in `AssignToVarNumber`, so the code looks like this:

    if (!getStringArg()) { return false; }
    StringVarValues.set(AssignToVarNumber, StringConstant);

### Command line parsing: expressions
There are two different kinds of expressions: those that evaluate to a number (a numeric expression) and those that evaluate to a string (a string expression). Usually a command knows the type of each parameter, so it knows what kind of expression to look for. Some commands do not know. When PRINT starts parsing an expression, it can't tell if it is working on a numeric or string expression. It starts by calling the numeric expression parser, `evalNumericExpression()`. If that fails, it calls the string expression parser, `evalStringExpression()`.

PRINT can check both types of expression because `evalNumericExpression()` does not advance `LineIndex` unless it successfully evaluates a complete numeric expression. This is common among methods that examine the program line. They typically advance `LineIndex` only if they find what they are looking for. As a programmer of command execution functions, you must always be aware when you call a parsing function what that function does to `LineIndex`.

Low-level helpers:
* `isEOL()`: `false` if `LineIndex` is out of bounds, or if it points to a newline, else `true`.
* `checkEOL()`: `true` if `isEOL()` returns true; otherwise posts a runtime-error and returns `false`.
* `isNext(char)`: `true` if there is another character on the line and it matches the expected character; bounds-checks `LineIndex`, and advances `LineIndex` only when returning `true`. This little method is surprisingly powerful, and because of its side-effects it can be tricky to use. Use it carefully, but do use it!
* `evalStringExpression()`: not a helper, but the actual string expression parser. It leaves its result in the "global" String object `StringConstant`. Usually, this should *not* be called directly.
* `getStringArg()`: a thin wrapper around `evalStringExpression()` that verifies that the string expression is not also a logical expression -- a logical expression is a numeric type, not a string type. It also checks if the result is `null` -- this was put in to catch a serious bug that (probably!) no longer exists. You should almost always use this method instead of invoking `evalStringExpression()` directly. Otherwise the tendency is to forget to check `SEisLE`.
* `evalNumericExpression()`: not a helper, but the actual numeric expression parser. It leaves its result in the "global" Double object `EvalNumericExpressionValue`. There is no harm in calling this directly.
* `getArgAsNum()`: a wrapper around `evalNumericExpression()` written specifically for the BASIC! `TIME()` function. I include it here as an example of what can be done.
* [TODO: is this list complete?]

There are very few high-level functions for expressions, and they are rarely used -- this an area of BASIC! that needs some thought and planning. Today, most of the high-level functions are dedicated to a set of related commands. For example, the SQL commands have these helpers
* `getDbPtrArg(): checks if any databases are open, gets a numeric variable, and verifies that its value is in the range of the database list indices. The method sets runtime errors if any of these conditions are not met.
* `getVarAndDbPtrArgs(int[])`: like `getDbPtrArg()`, but expects two numeric variables, the second of which is a database pointer.

These examples demonstrate some of the reasons that there are so few high-level functions for expressions.
* Most functions return boolean status values, with actual information returned as side-effects in "globals". If two numeric variables are required, fetching the second overwrites the values obtained fetching the first. The parameter of `getVarAndDbPtrArgs(int[])` is a two-element array used to return values to the caller. The method copies `theValueIndex` set by the variable parser for each of the two numeric parameters into the two array elements.
* It is almost true to say that every command is a special case. These helpers can't be used by any non-SQL commands because they perform database operations, and they can set runtime errors specific to SQL problems.
* The SQL commands that use these helpers take a numeric variable argument and use it as *input*. Strictly speaking, this could be considered a bug -- the database pointer should be an expression, not a variable. (However, if we decide to change it, using the helper saves us some work: changing the argument type in the helper changes it in several SQL commands.)

I believe there are enough common combinations of command parameters to justify building a set of high-level helpers for expressions.

[TODO: look up other high-level helpers; maybe they should be listed here.]
[TODO: write more high-level helpers?]

### Command execution (state and resource management)

***

This is a Work In Progress, what remains is TODO and TBD, pending whenever I can get to it.

For now I will make only one really crucial comment: be very careful with `isNext(char)`. It has a side-effect -- it advances the global `LineIndex` -- but *only* if it returns `true`. If the next command line character does not match the target (the argument), the method returns `false` and does *not* consume the character. It is surprisingly powerful, and there are lots of examples of how to use it correctly.

[TODO: continue with the "Command execution functions" section]<br>
[TODO: describe appropriate handling of BASIC! and system resources]<br>
[TODO: describe using an Intent to launch an Activity that is another part of BASIC!, like GR, Web, or CameraView]<br>
[TODO: break this up into several hyperlinked pages]