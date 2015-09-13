# Directory structure

After short research [this type of directory structure](http://hiltmon.com/blog/2013/07/03/a-simple-c-plus-plus-project-structure/) meets our needs.

| Directory       | Description
| ----------------|---
|/                |The root directory only contains a Makefile and README.
|/bin             |The output executable(s) go here.
|/build           |Contains all object files and is removed on clean.
|/docs            |Doxygen generated document files belong here.
|/include         |All project header files.
|/include/vendor  |All necessary third-aprty header files that do not exist under `/usr/local/include`.
|/lib             |Any libs that get compiled by the project.
|/source          |Application source files.
