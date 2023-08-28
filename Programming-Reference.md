C++ is a general purpose programming language that provides a good middle ground between being able to program in terms that make sense to a human (high level), as well as being able to access memory in ways tied closer to how they are stored within the computer itself (low level). All M.E.A.P. programming in this class will take place using C++ in the Arduino environment. The Arduino environment adds some handy functions that make C++ work better with the specific hardware of the microcontroller (ESP32) we are using, but this document will focus on general C++ features. This page is in part adapted from the Microsoft C++ language documentation, for a much more thorough explanation (that goes far beyond the scope of this class) refer to it [here](https://learn.microsoft.com/en-us/cpp/cpp/?view=msvc-170).

## Basic Syntax

C++ code consists of lines of code that execute sequentially. Every line MUST end with a semicolon. A single line of code may look like the following, which calls (uses) the function called "myFunction". 

```
myFunction();
```

Within a line you could also perform math operations. C++ includes all operations you would find on a basic calculator such as addition, subtraction, multiplication, division, etc.

```
2 + 3;
9 / 2;
```



## Data Types

## Declarations and Definitions