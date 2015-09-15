# Tutorial: Avoiding excessive nesting

Theme: readability, maintainability, code quality

>Now, some people will claim that having 8-character indentations makes
the code move too far to the right, and makes it hard to read on a
80-character terminal screen.  The answer to that is that if you need
more than 3 levels of indentation, you're screwed anyway, and should fix
your program.

## Motivation
* Functions should be short
* Functions should do ONE THING!

As you add more indents to your code, you add more nested logic and your code gets harder to understand. It's more about being able to maintain rather than compile, process, or perform optimally. I also think that each level of indentation typically means you're doing another thing.

* Use as few levels of indentation as possible in each method

## Strategies

### Extracting to methods
http://blogs.msdn.com/b/cellfish/archive/2009/08/16/object-calisthenics-rule-1-use-one-level-of-indentation-per-method.aspx

https://sourcemaking.com/refactoring/extract-method

* Extract methods to their own functions
* Someone might say that this is just another level of indirection
  * The function is now harder to understand because it uses other functions
  * This is only true if the method names are poorly named
  * The function 'FormatRow' _actually formats a row_, thats what it does
* Now someone might say that more methods means bad performance
  * Good old saying; Premature optimization is evil
    * Do the optimization after profiling and where its needed
    * Readability and maintainability should **always** be more important
  * Believe in the compilers ability to optimize code for you

** Find a good example here! Probably from Angry Castle sources. **

### Don't use "Else" keyword
* Early return
  * The condition can be either optimistic
    * meaning you have conditions for your error cases and the rest of your method follows the default scenario
  * or you can adopt a **defensive approach** (link to defensive programming here)
    * meaning you put default scenario into a condition
      * if its not satisfied, then you return an error status
    * this is often better, since it prevents potential issues you didn't think about

#### Example (wrong)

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
Now what we see here a

## Tools
Using tabs of 8 characters for indentation and maximum of 80 characters per line forces us to not nest expressions too deep.

## TLDR
* Spoiler, it is practical