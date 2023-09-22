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

### Comments
Often you will want to write notes to yourself within your code that you don't want to be executed. We call these comments and there are two ways to designate them.

In-line comments are designated with the syntax: "//"
Any text following the two slashes will be tagged as a comment and will not be executed by the computer when you go to upload your program.

You can also define multi-line comments with the pair of symbols "/*" which starts a comment, and "*/" which terminates a comment. The following are two ways to comment what a line of code does. As your programs get more complex it becomes increasingly important to comment your code so you remember what each block is doing.

```
2 + 3; // adding two numbers together

/* NOTE:
the following line divides two numbers*/
9 / 2;
```



### Variables
In most cases in computer programs, once we perform an operation we want to do something with the result. For example if we have a number representing the frequency of an oscillator, we may want to multiply that number by two to raise the oscillator's pitch by an octave. For the purposes of storing and retrieving data, we have variables. A variable is a piece of data that we store under a specific name to be used again later. It can be a number, a word (string), it can be a sequence of numbers (array) or many other things.

The name we choose for a variable is completely arbitrary but must follow these rules:

    Names can contain letters, digits and underscores
    Names must begin with a letter or an underscore (_)
    Names are case sensitive (myVar and myvar are different variables)
    Names cannot contain whitespaces or special characters like !, #, %, etc.
    Reserved words (like C++ keywords, such as int) cannot be used as names

It is recommended that most variable names begin with a lowercase letter and proceed in camel case, where the first letter of each subsequent word is capitalized, for example: myCoolVariable

If we have created a variable, we can then store data in it using the assignment operator "=". The assignment operator will take whatever is on its right side and assign it to whatever is on the left side. From our oscillator pitch example above we might write the following lines of code:

```
myFrequency = 440;
myNewFrequency = myFrequency * 2;
```
 
The first line takes the number 440 stores it in the variable "myFrequency". In the second line we then use the variable "myFrequency" which stores the value "440", multiply it by 2, giving us the result 880 and stores the result in the variable "myNewFrequency".


## Declarations and Data types

If we were to run the above lines of code on their own, we would get an error. In C++ you need to declare (or create) your variables before they can be used. When you declare a variable you give it a name and specify what type of data it will contain. At the computer level, all data is stored as ones and zeros, and declaring a data type tells the computer how many bits (a single instance of either a one or a zero) to set aside and how it should interpret the data stored in them. Some common data types we might encounter are:

    int - stores integers (whole numbers), without decimals, such as 123 or -123
    float - stores floating point numbers, with decimals, such as 19.99 or -19.99
    char - stores single characters, such as 'a' or 'B'. Char values are surrounded by single quotes
    string - stores text, such as "Hello World". String values are surrounded by double quotes
    bool - stores values with two states: true or false

More detailed descriptions of the data types we will use with M.E.A.P. will follow in another document.

The following line of code creates a variable named myVar that will store an integer number.
```
int myVar;
```

Going back to our frequency example there are two ways we can declare our variables.

```
int myFrequency;
int myNewFrequency;
myFrequency = 440;
myNewFrequency = myFrequency * 2;
```

or

```
int myFrequency = 440;
int myNewFrequency = myFrequency * 2;
```

These both work just fine, it is okay to declare variables without setting a value to them and it is also okay to set a value to them in the same line as declaring them. Just be aware that in the first case, we don't know what the value of the variable myFrequency is until we set it to 440. If we tried to access it before then, its value could be zero or it could be some random number that was stored in the same memory location the last time we ran a program. Always set a value to your variables before using them.


## Functions
A function is a block of code that performs some operation. A function can optionally define input parameters that enable callers to pass arguments into the function. A function can optionally return a value as output. Functions are useful for encapsulating common operations in a single reusable block, ideally with a name that clearly describes what the function does. The following function accepts two integers from a caller and returns their sum; a and b are parameters of type int.

```
int sum(int a, int b)
{
    return a + b;
}
```

The function can be invoked, or called, from any number of places in the program. The values that are passed to the function are the arguments, whose types must be compatible with the parameter types in the function definition.

```
    int i = sum(10, 32);
    int j = sum(i, 66);
```

### Declaring a function
Functions need to be created once within a program, in global scope (ie. not within setup() or loop() or any other function) and can then be used at any point in your code. 

The required parts of a function definition are:
  - The return type, which specifies the data type of the value that the function returns, or void if no value is returned.
  - The function name, which must begin with a letter or underscore and can't contain spaces.
  - A list of parameters, including their data type and name. These parameters are local variables that can be accessed from within the function body.

The body of the function is contained within curly brackets and contains one or more lines consisting of what the function actually does.
A function's body typically ends with a **return** line. When the **return** line is reached, the function will immediately return whatever value is listed to the right of the word "return" and exit the function, even if there are more lines after the **return** line.


## Arrays

Without going into too much detail, an array is a sequence of objects of the same type that can be accessed through a single variable name. If we think of a single variable as a box that we can put a piece of data in, then an array would be a box that contains several other boxes.

Arrays are defined similarly to other variables with some slight additions. 
  - Similar to regular variables, you must specify the data type that will be stored in the array
  - Arrays follow the same naming rules as variables
  - You must specify the size of your array (ie. how many pieces of data you want to store in the array) as follows:

```
    int myArray[10]; // this creates an array called "myArray" that stores 10 integers
```
  - If you want to define all the values of your array when you define it you list these values within curly brackets.

```
    int myArray[3] = {12, -3, 74}; // this creates an array called "myArray" that stores 3 integers and defines those integers
```

### Indexing
Once an array has been created, the process of accessing members of the array to retrieve or replace them is called indexing and uses square brackets [].

In C++ and many other programming languages, indexing begins with the number 0 instead of 1. The first member of our array is at index #0, the second is at index #1 etc.

```
    int myValue = myArray[0]; // this line grabs the value from array at index 0 and assigns it to the new variable myValue
```

```
    myArray[1] = 20; // this line sets the value of myArray at index to 20, replacing whatever value was there before
```


 
## Conditionals
Conditional statements are coding tools that perform a certain kind of check onto a variable, and then make a choice based on the result of this inspection. 

### if-else statements
The most popular conditional statement is the **if-else condition**. In a nutshell, the program will check if something meets the condition, if yes, a defined action is performed. If not then a different action is taken, or perhaps no action at all. The simplest way to use an if-else is to check the state of a boolean (a variable that contains either the value _true_ or the value _false_). 

The following example creates a boolean variable that represents the state of a button. The if statement checks whether this variable is true or false. If it is true (perhaps representing that the button is pressed) it sets a variable called volume to 1, however if it is false (perhaps representing that the button is not pressed) it sets the volume variable to zero. This is the basic logic of how we could use a button to trigger a note.

```
bool buttonPressed = false;
int volume;

if(buttonPressed){
  volume = 1;
} else {
  volume = 0;
}
```

Conditional statements are often used alongside comparison operators, which return a boolean true or false depending on the values compared.

```
The types of condition we can implement are the following
  `if a == b` equality (returns true if a is equal to b)
  `if a < b` check if smaller (returns true if a is smaller than b)
  `if a <= b` check if smaller or equal (returns true if a is equal to or smaller than b)
  `if a > b` check if bigger (returns true if a is larger than b)
  `if a >= b` check if bigger or equal (returns true if a is equal to or larger than b)

We can also implement a negative condition using the `!` operator
  `if a != b` check if `a` is NOT equal to `b` (returns true if a is not equal to b)
```

The following is an if statement that compares two numbers.
```
int a = 10;
int b = 20;
int c;
if (a < b){
  c = 1;
} else {
  c = 2;
}
```

If statements can have more that two cases using the elseif statement. The following example checks if a midi note number is a C4, E4, or G4 and if so attenuates the volume by an amount specific to each note, and otherwise sets the volume to maximum.
```
int midiNoteNum = 61;
int volume;

if (midiNoteNum == 60){
  volume = 0.5;
} else if (midiNoteNum == 64){
  volume = 0.25;
} else if (midiNoteNum == 67){
  volume = 0.125
} else {
  volume = 1;
}
```

You can also have a single if statement be conditional upon multiple cases using && (the and operator) or || (the or operator)
```
a && b evaluates as true only if both a and b are true
a || b evaluates as true if either a or b are true
```

The following example checks if a midi note is within a certain range (in this case between C4 and B4) and mutes it if it isn't.
```
int midiNoteNum = 10;
int volume;

if (midiNoteNum >= 60 && midiNoteNum < 72){
  volume = 1;
} else {
  volume = 0;
}
```


### Switch statements
The switch statement can be thought of as a shorthand for else if statements checking equality of a single variable. In a switch statement you name the variable you are comparing and create several cases of values you want to compare it to. If it matches this value, the code within the case block will be executed. The "default" case is analogous to the "else" case from the if-else statement, and executes only if none of the other cases are true.

The following block checks the value of the variable buttonNum. If it equals 0, the midiNoteNum variable is set to 60 (C4), if it equals 1 it is set to 62 (D4), if it equals 2 it is set to 64 (E4) and if it equals none of these, it is set to 72 (C5).
```
int buttonNum = 2;

int midiNoteNum;

switch(buttonNum){
  case 0:
    midiNoteNum = 60;
    break;
  case 1:
    midiNoteNum = 62;
    break;

  case 2:
    midiNoteNum = 64;
    break;
  default:
    midiNoteNum = 72;
}

```



## Looping

Loops are a very powerful programming tool. They allow **iterative operations** to be coded in a fast and efficient way making repeatable operations progress through your data. There are 2 main loops that we should know. The **FOR Loop** and the **WHILE Loop**



### for loops

For loops are used when you know how many times you want this block of code to execute. 
```
for(intialization; boolean expression; update){
 //statements
} //end for loop

```
"Initialization" is the creation of a variable which will be used to keep track of looping. This gets run just once, when your code first enters the loop.
The "boolean expression" is a condition which is checked each time through the loop. If the condition is true, the loop will execute another time, but if it is false, your code will exit the loop and continue to the rest of your program. 
The "update" is an expression which runs once after each pass through the loop.

A common usage is defining a looping variable in the initialization, setting a maximum value for that variable in the boolean expression section and incrementing it in the update section. For example, you may create a looping variable called "i", set its initial value to zero, its maximum to eight and increment it by one each time through the loop. In this case, the loop will repeat exactly eight times with the variable "i" taking on the value "0" in the first loop, "1" in the second loop, and increasing up to "7" in the final loop.



Example:

Assuming we have a function that will play a note from a C major scale when given the number of the degree you want to play. The following will sequentially play each note going up one octave of the scale with 1000ms of rest between notes. (Note that in actuality the delaying process will be a little more complicated, this is just to demonstrate how the loop works)

```
for(int i = 0; i < 8; i++){
 playScaleDegree(i)
 delay(1000);
} //end for loop

```

### while loops

While loops are a more general case of loop and aren't used as often as for loops. In their structure you only define a boolean condition. The loop will continue executing as long as that condition is met. You use these when you don't already know how many times you want the loop to execute.

Example: Random melody generator

A musical example of a while loop could be in the case of a random melody generator. Maybe you want to generate a melody of arbitrary length that ends whenever you first encounter a C3. Assume a function generateNote() which will randomly generate a note and refer to it by its MIDI note number.

```
int myNote = 62; // our first note is D3 (MIDI note number 62)
while(myNote != 60){ // loop will continue to execute so long as myNote is not equal to 60, which is the MIDI note number for C3
  myNote = generateNote();
  playMidiNote(myNote); // this line assumes a function that will play a note given its MIDI note number
}
```




## Defining functions

## Objects

## Libraries

## Scope
