# Tutorial: Avoiding excess nesting

** This tutorial hasn't been finished **

>Now, some people will claim that having 8-character indentations makes
the code move too far to the right, and makes it hard to read on a
80-character terminal screen.  The answer to that is that if you need
more than 3 levels of indentation, you're screwed anyway, and should fix
your program.

## Problem
As you add more indents to your code, you add more nested logic and your code gets harder to understand. It's more about being able to maintain rather than compile, process, or perform optimally.

## Tools
Using tabs of 8 characters for indentation and maximum of 80 characters per line forces us to not nest expressions too deep.

Defensive coding style, returning early.

## Example

One level of indentation per method. I know what you are thinking; when we have to do a loop, and then make a subloop, we are already at 3 levels of indentation! So this just isn't practical, right?

## TLDR
* Spoiler, it is practical