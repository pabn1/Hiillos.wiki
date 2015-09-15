# Tutorial: Avoiding nesting

Theme: readability, maintainability, code quality

>Now, some people will claim that having 8-character indentations makes
the code move too far to the right, and makes it hard to read on a
80-character terminal screen.  The answer to that is that if you need
more than 3 levels of indentation, you're screwed anyway, and should fix
your program.

## Motivation

Functions should be kept short and more importantly **do one thing**.

As you add more indents to your code, you add more nested logic and your code gets harder to understand. It's more about being able to maintain rather than compile, process, or perform optimally. Nested control structures in a method are a signal that you're working at multiple level of abstraction, and that means you’re doing more than one thing.

Most of the time, you can't easily understand the code without _compiling_ it in your head, especially if you have various conditions at different level, or a loop in another loop.

As a general rule of thumb, use as few levels of indentation as possible in each method. Here we figure out how.

## Strategies

### Don't use `else` keyword

In conditional statements, the condition can be either optimistic, meaning you have conditions for your error cases and the rest of your method follows the default or you can adopt a **defensive approach**, meaning you put default scenario into a condition, if its not satisfied, then you return an error status. The latter is often better, since it prevents potential issues you didn't think about. _These occurances can happen when we have multiple states and all of the sudden we receive a state we didn't think about._

Let's start with something simpler.

#### Example (wrong)

In this example we have an inventory which holds our items. The inventory has a maximum weight of 100 and, for whatever reason, it won't accept broken items. Take a look at the `add()` method.

[See the whole code here!](https://gist.github.com/pabn1/feda60bd1d2e28ea0bdc)
```cpp
class Inventory
{
public:
        Inventory() :
                max_weight_(100)
        {};
        ~Inventory() {};

        bool add(Item *item) {
                int total = weight() + item->weight();

                if (total < max_weight_) {
                        if (!item->broken()) {
                                items_.push_back(item);
                                std::cout << item->name()
                                        << " added to inventory!" << std::endl;

                                return true;
                        } else {
                                std::cout << "You cannot add broken items!"
                                          << std::endl;
                                return false;
                        }
                } else {
                        std::cout << "Inventory is full!" << std::endl;
                        return false;
                }
        }

        int weight() {
                int total = 0;

                for (auto &item : items_) {
                        total += item->weight();
                }

                return total;
        };
private:
        std::vector<Item *> items_;
        int max_weight_;
};
```

You can often see this in the wild ([at least in the web industry](https://i.imgur.com/BtjZedW.jpg)). Sure, the code works, but it can be very hard to interpret, which is a symptom of the nested `if`-statements. The task isn't very complicated, but we are not looking very good here - imagine if we had even more checks! Let's try to improve this;

#### Example (fixed)

[See the whole code here!](https://gist.github.com/pabn1/5f956be89b5382855444)

```cpp
class Inventory
{
public:
        Inventory() :
                max_weight_(100)
        {};
        ~Inventory() {};

        bool add(Item *item) {
                int total = weight() + item->weight();

                if (total > max_weight_) {
                        std::cout << "Inventory is full!" << std::endl;
                        return false;
                }

                if (item->broken()) {
                        std::cout << "You cannot add broken items!"
                                  << std::endl;
                        return false;
                }

                items_.push_back(item);
                std::cout << item->name() << " added to inventory!"
                          << std::endl;

                return true;
        }

        int weight() {
                int total = 0;

                for (auto &item : items_) {
                        total += item->weight();
                }

                return total;
        };
private:
        std::vector<Item *> items_;
        int max_weight_;
};
```
Here we go, way more readable. An easy way to remove the else keyword is to rely on the early return solution. The `return` isn't the solution by itself, but checking for errors is. The `return` could be replaced by throwing an exception, having an assert or logging and returning and so on.

_Also note that the classes would be separated to different files, which would free one level of indentation and we could fit our messages to one line._

### Extracting to methods

The other way to prevent nesting is to extract methods to smaller ones.

Even if your long function works perfectly now, someone modifying it in a few months may add new behavior. This could result in bugs that are hard to find. Keeping your functions short and simple makes it easier for other people to read and modify your code.

Someone might say that this is just another level of indirection; the function is now harder to understand because it uses other functions. This is only true if the methods are poorly named. In this example, the function `whatever function` _acutally <whatever it does>_, that's what it does!

Now someone might say that more methods means bad performance. In [Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth)'s paper "Structured Programming with GoTo Statements", he wrote:
>Programmers waste enormous amounts of time thinking about, or worrying about, the speed of noncritical parts of their programs, and these attempts at efficiency actually have a strong negative impact when debugging and maintenance are considered. We should forget about small efficiencies, say about 97% of the time: **premature optimization is the root of all evil**.

The paper was published in December 1974, which is quite a while ago. These days we have very powerful compilers and we should believe in the compilers ability to optimize the code for you.

If there is a need for an optimization, profiling comes first and we define the bottlenecks and optimize those. Therefore, readability and maintainability comes always first.

## Summary
As you can imagine, in rare cases you have no choice but to have quite deep levels of indentation, but almost always it is a [code smell](https://en.wikipedia.org/wiki/Code_smell).

[As stated in the Hiillos coding style page](https://github.com/pabn1/Hiillos/wiki/Coding-style#indentation), we use tabs that are 8 character in length and maximum line width of 80. This is also a tool to help you to keep your nestings in appropriate levels, likewise as keeping functions under 50 lines of code.

All in all, everything here comes down to trying make the code simpler. Often times these problems can also be solved by using Strategy, State, Command, Decorator, Composite or other patterns. Of course, if your algorithm isn't sufficiently complicated to justify a pattern, refactoring to one will only complicate your design. Tools given in this tutorial should be your first attempts.

## TLDR
* Never use `else`-keyword
* Use defensive coding approach
  * Have the error cases at the top of the function
    * Return early
* Extract functions to smaller ones
  * Try to ensure that each method does exactly one thing
  * More than 4 or 5 nested if/switch/loop/try-statements should be extracted into their own functions
* If none above works, try to find a design pattern that suits

### Todo
* Methods or functions consistency
* Proofread
* Extracting to methods title
* Extracting to methods example
* ' consistency