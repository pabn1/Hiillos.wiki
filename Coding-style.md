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