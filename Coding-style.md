# Coding style

The coding style used in the project is a mix of [Google C++ coding style](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html) and the good old [Linux kernel coding style](https://www.kernel.org/doc/Documentation/CodingStyle), with [Doxygen annotations](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html). This page will reference the highlights of the standards we are using in the project.

You can also refer [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md).

## Formatting

### Astyle

You can easily apply (most) styles with following astyle options:

``astyle --style=linux --indent=tab=8 --indent-labels --break-blocks --pad-oper --pad-header --unpad-paren --align-pointer=name --align-reference=name --add-brackets --close-templates --max-code-length=80 --lineend=linux --recursive ./sources/*.cpp ./include/*.h``

### Indentation

From kernel coding style, chapter 1 and 2:

>Tabs are 8 characters, and thus indentations are also 8 characters.
There are heretic movements that try to make indentations 4 (or even 2!)
characters deep, and that is akin to trying to define the value of PI to
be 3.

>Rationale: The whole idea behind indentation is to clearly define where
a block of control starts and ends.  Especially when you've been looking
at your screen for 20 straight hours, you'll find it a lot easier to see
how the indentation works if you have large indentations.

>Now, some people will claim that having 8-character indentations makes
the code move too far to the right, and makes it hard to read on a
80-character terminal screen.  **The answer to that is that if you need
more than 3 levels of indentation, you're screwed anyway, and should fix
your program.**

>In short, 8-char indents make things easier to read, and have the added
benefit of warning you when you're nesting your functions too deep.
Heed that warning.

>Don't put multiple statements on a single line and don't put multiple assignments on a single line either. Kernel coding style is super simple. Avoid tricky expressions.

>The limit on the length of lines is 80 columns and this is a strongly
preferred limit.

>Statements longer than 80 columns will be broken into sensible chunks, unless
exceeding 80 columns significantly increases readability and does not hide
information. Descendants are always substantially shorter than the parent and
are placed substantially to the right. The same applies to function headers
with a long argument list. However, never break user-visible strings such as
printk messages, because that breaks the ability to grep for them.

#### TLDR
* Use tabs that are 8 characters in length
* Length of line is 80 columns
* Break long statements to sensible chunks

### Placing braces and spaces

#### Control structures
>Unlike the indent size, there are few technical reasons to
choose one placement strategy over the other, but the preferred way, as
shown to us by the prophets Kernighan and Ritchie, is to put the opening
brace last on the line, and put the closing brace first, thusly:

```cpp
if (x is true) {
        we do y
}
```
>This applies to all non-function statement blocks (if, switch, for, while, do).
The preferred way to ease multiple indentation levels in a switch statement is
to align the "switch" and its subordinate "case" labels in the same column
instead of "double-indenting" the "case" labels.
```cpp
switch (action) {
case KOBJ_ADD:
	return "add";
case KOBJ_REMOVE:
	return "remove";
case KOBJ_CHANGE:
	return "change";
default:
	return NULL;
}
```

#### Classes, structs and functions

##### Functions
From [Google C++ coding style, Function Declarations and Definitions chapter](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html#Function_Declarations_and_Definitions)

>Return type on the same line as function name, parameters on the same line if they fit. Wrap parameter lists which do not fit on a single line as you would wrap arguments in a function call.

>Functions look like this:
```cpp
ReturnType ClassName::FunctionName(Type par_name1, Type par_name2) {
        DoSomething();
        ...
}
```
>If you have too much text to fit on one line:
```cpp
ReturnType LongClassName::ReallyReallyReallyLongFunctionName(
        Type par_name1,  // 8 space indent
        Type par_name2,
        Type par_name3) {
                DoSomething();  // 16 space indent
                ...
}
```
>The open parenthesis is always on the same line as the function name. There is never a space between the function name and the open parenthesis. There is never a space between the parentheses and the parameters.

>The open curly brace is always at the end of the same line as the last parameter. The close curly brace is on the last line by itself.

>All parameters should be aligned if possible.

#### Spaces

From kernel coding style chapter 3.1:

>Use a space after (most) keywords. The
notable exceptions are sizeof, typeof, alignof, and __attribute__, which look
somewhat like functions (and are usually used with parentheses in Linux,
although they are not required in the language, as in: "sizeof info" after
"struct fileinfo info;" is declared).

>So use a space after these keywords
```cpp
if, switch, case, for, do, while
```
>but not with
```cpp
sizeof, typeof, alignof
```
>E.g
```cpp
s = sizeof(struct file);
```
>instead.

>When declaring pointer data or a function that returns a pointer type, the
preferred use of '*' is adjacent to the data name or function name and not
adjacent to the type name.  Examples:
```cpp
char *linux_banner;
unsigned long long memparse(char *ptr, char **retptr);
char *match_strdup(substring_t *s);
```
>Use one space around (on each side of) most binary and ternary operators,
such as any of these:
```cpp
	=  +  -  <  >  *  /  %  |  &  ^  <=  >=  ==  !=  ?  :
```
>but no space after unary operators:
```cpp
	&  *  +  -  ~  !  sizeof  typeof  alignof  __attribute__  defined
```
>no space before the postfix increment & decrement unary operators:
```cpp
	++  --
```
>no space after the prefix increment & decrement unary operators:
```cpp
	++  --
```
>and no space around the ```.``` and ```->``` structure member operators.

>Do not leave trailing whitespace at the ends of lines.
Configure your editor of choice to remove trailing spaces.

#### TLDR
* Opening brace last on the line, closing brace first
* So use a space after these keywords
  * if, switch, case, for, do, while
* Do not use space after these keywords
  * sizeof, typeof, alignof
  * use ```s = sizeof(struct file);``` instead
* One space on each side of most binary and ternary operators
* No space after unary operators
* No space before the postfix increment & decrement operators
* No space after the prefix increment & decrement operators
* Do not add spaces around (parenthized expressions).

## Naming

From [Google C++ coding style, naming chapter](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html#Naming):

### General
>Function names, variable names, and filenames should be descriptive; eschew abbreviation. Give as descriptive a name as possible, within reason. Do not worry about saving horizontal space as it is far more important to make your code immediately understandable by a new reader. **Do not use abbreviations that are ambiguous or unfamiliar to readers outside your project, and do not abbreviate by deleting letters within a word.**
>Good examples:
```cpp
int price_count_reader;    // No abbreviation.
int num_errors;            // "num" is a widespread convention.
int num_dns_connections;   // Most people know what "DNS" stands for.
```
>Bad examples:
```cpp
int n;                     // Meaningless.
int nerr;                  // Ambiguous abbreviation.
int n_comp_conns;          // Ambiguous abbreviation.
int wgc_connections;       // Only your group knows what this stands for.
int pc_reader;             // Lots of things can be abbreviated "pc".
int cstmr_id;              // Deletes internal letters.
```

### File names
Filenames should be CamelCase with first letter being capitalized. C++ files should end in .cpp and header files should end in .h.

### Type Names
>The names of all types — classes, structs, typedefs, and enums — have the same naming convention. Type names should start with a capital letter and have a capital letter for each new word. No underscores.
```cpp
// classes and structs
class UrlTable { ...
class UrlTableTester { ...
struct UrlTableProperties { ...
// typedefs
typedef hash_map<UrlTableProperties *, string> PropertiesMap;
// enums
enum UrlTableErrors { ...
```

### Variable names
>The names of variables and data members are all lowercase, with underscores between words. Data members of classes (but not structs) additionally have trailing underscores. _(NOTE: consider this again?)_
>Common variable name example:
```cpp
string table_name;  // OK - uses underscore.
string tablename;   // OK - all lowercase.
string tableName;   // Bad - mixed case.
```
>Class data member example:
```cpp
class TableInfo {
private:
        string table_name_;  // OK - underscore at end.
        string tablename_;   // OK.
        static Pool<TableInfo>* pool_;  // OK.
};
```

### Constant names
From kernel coding style, chapter 12:
>Names of macros defining constants and labels in enums are capitalized.
```cpp
#define CONSTANT 0x12345
```
Enums are preferred when defining several related constants.

### Function names
From [Google C++ coding style, function names chapter](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html#Function_Names):

>Functions use CamelCase. Accessors and mutators (set and get functions) use snake_case().

Avoid using accessors and mutators in favor of direct member accessing, unless there is additional logic associated.

### Namespace names
>With named namespaces, choose the name based on the project, and possibly its path. Do not use a using-directive. Do not use inline namespaces. Namespace names are all lower-case, and based on project names and possibly their directory structure: google_awesome_project.

### TLDR
* Give descriptive names
* Do not use abbrevations
* Type names (classes, structs, typedefs and enums) use CamelCase
* Variables use snake_case
  * Class data members have trailing underscore_

## Classes

From [Google C++ coding style, Classes chapter](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html#Classes):

>Avoid doing complex initialization in constructors (in particular, initialization that can fail or that requires virtual method calls). If your object requires non-trivial initialization, consider using a factory function or Init() method.

>Structs should be used for passive objects that carry data, and may have associated constants, but lack any functionality other than access/setting the data members. The accessing/setting of fields is done by directly accessing the fields rather than through method invocations.

### Functions

From kernel coding style, chapter 6:
>Functions should be short and sweet, and do just one thing.  They should
fit on one or two screenfuls of text (the ISO/ANSI screen size is 80x24,
as we all know), and do one thing and do that well.

>The maximum length of a function is inversely proportional to the
complexity and indentation level of that function.  So, if you have a
conceptually simple function that is just one long (but simple)
case-statement, where you have to do lots of small things for a lot of
different cases, it's OK to have a longer function.

>However, if you have a complex function, and you suspect that a
less-than-gifted first-year high-school student might not even
understand what the function is all about, you should adhere to the
maximum limits all the more closely. Use helper functions with
descriptive names (you can ask the compiler to in-line them if you think
it's performance-critical, and it will probably do a better job of it
than you would have done).

>Another measure of the function is the number of local variables. **They
shouldn't exceed 5-10, or you're doing something wrong. Re-think the
function, and split it into smaller pieces.** A human brain can
generally easily keep track of about 7 different things, anything more
and it gets confused. You know you're brilliant, but maybe you'd like
to understand what you did 2 weeks from now.

>In source files, separate functions with one blank line.

### TLDR
* Avoid doing complex initialization in constructors
* Functions are short and do just one thing
* They should fit to around ~40-50 lines of code
* Maximum of 10 local variables
* Separate functions with one blank line

## Commenting and documenting

### General

From kernel coding style, chapter 8:

>NEVER try to explain HOW your code works in a comment: it's much better to
write the code so that the _working_ is obvious, and it's a waste of
time to explain badly written code. Generally, you want your comments to tell WHAT your code does, not HOW.

> Try to avoid putting comments inside a function body: if the
function is so complex that you need to separately comment parts of it,
you should probably go back to last chapter for a while.

>Instead, put the comments at the head of the function, telling people what it does, and possibly WHY it does
it. You can make small comments to note or warn about something particularly clever (or ugly), but try to avoid excess.

>The style of comments is the C89 ```/* ... */``` style.
The preferred style for long (multi-line) comments is
```cpp
	/*
	 * This is the preferred style for multi-line
	 * comments in the Linux kernel source code.
	 * Please use it consistently.
	 *
	 * Description:  A column of asterisks on the left side,
	 * with beginning and ending almost-blank lines.
	 */
```

However, do not be unnecessarily verbose or state the completely obvious.

### File comments
From [Google C++ coding style, File Comments chapter](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html#File_Comments):
>Every file should have a comment at the top describing its contents.

```cpp
/**
 * @file file_name.h
 * @brief Brief description of the file.
 * 
 * Here we can tell about this function more specifically.
 * This section can be left empty, if there is nothing to say.
 *
 * @todo What is to be done.
 * @bug If there is a bug.
 */
```

### Class comments

>Every class definition should have an accompanying comment that describes what it is for and how it should be used.
```cpp
/**
 * @brief Iterates over the contents of a GargantuanTable.
 * 
 * Here we can tell about this function more specifically.
 * This section can be left empty, if there is nothing to say.
 *
 * Sample usage:
 * @code
 *     GargantuanTableIterator* iterator = table->NewIterator();
 *
 *     for (iterator->Seek("foo"); !iterator->done(); iterator->Next()) {
 *             process(iterator->key(), iterator->value());
 *     }
 *     delete iterator;
 * @endcode
 */
class GargantuanTableIterator {
        ...
};
```

### Function comments
>Every function declaration should have comments immediately preceding it that describe what the function does. These comments should be descriptive ("Opens the file") rather than imperative ("Open the file"); the comment describes the function, it does not tell the function what to do. In general, these comments do not describe how the function performs its task.

These documentation blocks are used in the **header files**.

```cpp
/**
 * @brief Short explanation what the function does.
 * 
 * Here we can tell about this function more specifically.
 * This section can be left empty, if there is nothing to say.
 *
 * @param  param_name   Description of the parameter.
 * @param  param_name2  Description of the parameter.
 * @return type         Description of returned value.
 */
```

### Variable comments
>In general the actual name of the variable should be descriptive enough to give a good idea of what the variable is used for.

### TODO comments
>Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect.

>TODOs should include the string TODO in all caps, followed by the name, e-mail address, or other identifier of the person with the best context about the problem referenced by the TODO.

>A TODO is not a commitment that the person referenced will fix the problem.
```cpp
/* TODO(pabn1): Do this. */
/* TODO(Jouni Mäkelä): Do that. */
```

### TLDR
* Explain WHAT your code does, not HOW
* Don't explain the obvious
* Avoid putting comments in the function body
* Use C89-style `/* Multi-line comments */`
* Every header file should have a comment at the top describing its contents.
* Every class definition should have a comment that describes
    * What it is for
    * How it should be used
* Every function should have a comment that describes what it does
* **Use Doxygen annotations**