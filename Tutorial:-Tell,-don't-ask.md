# Tutorial: Tell, don't ask

Theme: maintainability, code quality

## Motivation, the problem
Object Calisthenics are programming exercises, formalized as a set of 9 rules invented by Jeff Bay in his book [The ThoughtWorks Anthology](http://www.amazon.com/The-ThoughtWorks-Anthology-Technology-Programmers/dp/193435614X). The book introduces 9 rules which focus on **maintainability**, **readability**, **testability** and **comprehensibility** of your code. In this tutorial we will take a look at the 9th rule, "No getters/setters/properties", better known as "Tell, don't ask"

You should _tell (command)_ objects what you want them to do; do not _ask (query)_ their state, make a decision, and then tell them what to do. It's okay to have an accessor to get the state of and object, as long as you don't use the result to make decisions outside the object.

Any decisions based entirely upon the state of one object should be made inside the object itself.

Getters and setters violate the [open / closed principle](https://en.wikipedia.org/wiki/Open/closed_principle), which is why they are [often considered evil.](https://stackoverflow.com/questions/565095/are-getters-and-setters-poor-design-contradictory-advice-seen)

According to the Law of Demeter, any method of an object should only call methods beloning to:
* itself
* any parameters that were passed in to the method
* any objects it created
* any composite objects

## Example
```cpp
class Game
{
public:
        Game() :
                score(0)
        {};

        public void setScore(int score)
        {
                score_ = score;
        }

        public int getScore()
        {
                return score_;
        }

protected:
        int score_;
}

int main()
{
        Game game;

        // Something happens, we gain score
        game.setScore(game.getScore() + ENEMY_KILLED_SCORE);
}
```

In the code above, the `getScore()` is used to make a decision, you choose how to
increase your score, instead of leaving this responsibility to the `Game` instance.

A better solution would be to remove the getters/setters, and to provide methods
that make sense. Remember, you must tell the class to do something, and you
should not ask it. In the following, you tell the game to update your score
as you destroyed `ENEMY_KILLED_SCORE` enemies.

```cpp
class Game
{
public:
        Game() :
                score_(0)
        {};

        public void addScore(int delta)
        {
                score_ += delta;
        }

protected:
        int score_;
}

int main()
{
        Game game;

        // Something happens, we gain score
        game.addScore(ENEMY_KILLED_SCORE);
}
```

It is game's responsibility to determine how to update the score.
In this case, you could keep the `getScore()` as you may want to display it
somewhere on the UI.

## Summary
The lesson is, it's very easy to reference an object and call different methods
based on the results. The trap can be avoided by designing the classes based on
their responsibilities, you can then progress naturally to specifying _commands_
that the class may execute, as opposed to queries that inform you as to the state
of the object. This also helps with reducing unnecessary dependencies.

## TLDR
* Tell objects what to do
* Don't make decisions about objects outside the object itself
* Avoid getters and setters

## TODO
* Tell me more about this Law of Demeter
* This tutorial is a terrible rip off of this article
http://williamdurand.fr/2013/06/03/object-calisthenics/#9-no-getters/setters/properties