# Tutorial: RAII and smart pointers

Theme: code quality

## Motivation
To void leaks and the complexity of manual resource management, we can use RAII technique and C++11 feature, smart pointers.
The idea behind both of these is similar; holding a resource is tied to object lifetime. When object is created, it allocates its resources. When the object is destroyed, it frees its resources. If the objects are destroyed properly, resource leaks do not occur.

## Examples

### RAII

Most overused RAII example is a file class.

Without RAII (bad)
```cpp
File file;
file.open("file.txt");
// Exception here means the file is never closed
loadFromFile(file);
file.close();

Player *player = new Player;
// Exception here means the entity is never deleted
doEntityStuff(player);
delete player;
```

### auto_ptr

### shared_ptr

### weak_ptr

### unique_ptr

## Summary

## TLDR
* RAII
* https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#Rr-summary-smartptrs

## TODO
* Everything
