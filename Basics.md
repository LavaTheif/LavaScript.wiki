# Basics

This page teaches you the basic syntax of LavaScript.

***
## Variables
Variables can be declared without specifying a value, you just set it equal to whatever you want.
```
myNumber = 5;
```

### Math operations 
Variables can be have operations performed on them such as adding, subtracting etc.
```
myNewNumber = 4;
System.log(myNumber-myNewNumber);
//Outputs 1
```
Valid operators: `+`, `-`, `/`, `*`

### Boolean operations
Boolean values can be manipulated with `&&` (and), `||` (or), `!` (not) and `^` (XOR).
```
boolean1 = true;
boolean2 = false;
System.log(boolean1 && boolean2);//False
System.log(boolean1 || boolean2);//True
System.log(boolean1 ^ boolean2);//True
System.log(boolean1 && !boolean2);//True
```
Note.  XOR can be used on integers too.

***
## Functions
Functions are declared with the `func` keyword.  They can be declared with any number of parameters, and a body that is executed.
```
func greet(name){
    System.log("Hello, "+name);
}
```
A function can then be called like this:
```
greet("Bob");//Prints "Hello, Bob"
greet(1010);//Prints "Hello, 1010"
```
Functions can also return values with the `return` keyword.  If no value is specified, then the program just exits the function, else the value specified is returned.

***
## For and While loops
***
## If and Else Statements
***
## Imports and Instances