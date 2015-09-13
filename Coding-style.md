# Coding style

The coding style used in the project is a mix of [Google C++ coding style](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html) and the good old [Linux kernel coding style](https://www.kernel.org/doc/Documentation/CodingStyle), with [Doxygen annotations](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html). This page will reference the highlights of the standards we are using in the project.

## Indentation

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

### TLDR
* Use tabs that are 8 characters in length
* Length of line is 80 columns
* Break long statements to sensible chunks

## Placing braces and spaces

### Control structures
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

### Classes, structs and functions

TBD.

### Spaces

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
>and no space around the '.' and "->" structure member operators.

>Do not leave trailing whitespace at the ends of lines.

### TLDR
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
TBD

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
From kernel coding style, chapter xx:
>Names of macros defining constants and labels in enums are capitalized.
```cpp
#define CONSTANT 0x12345
```
Enums are preferred when defining several related constants.

### Function names
From [Google C++ coding style, function names chapter](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html#Function_Names):

Functions use CamelCase. Accessors and mutators (set and get functions) use snake_case(). _You should avoid using accessors and mutators in favor of direct member accessing, unless there is additional logic associated._

### Namespace names
>With named namespaces, choose the name based on the project, and possibly its path. Do not use a using-directive. Do not use inline namespaces. Namespace names are all lower-case, and based on project names and possibly their directory structure: google_awesome_project.

### TLDR
_Not finished_
* Give descriptive names
* Do not use abbrevations
* Type names (classes, structs, typedefs and enums) use CamelCase
* Variables use snake_case
  * Class data members have trailing underscore_

## Functions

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
* Functions are short and do just one thing
* They should fit to around ~50 lines
* Maximum of 10 local variables
* Separate functions with one blank line