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