## Topics: 

* What is a function? Why use them?
* Processing/P5js functions vs. user-defined functions
* Arguments and parameters
* Return values
* Function scope
* Function overloading
* dist()
* Binary, hexadecimal

## Review

Just as creating variables can help prevent us from needing to hard-code values all over our application, writing functions can also help us avoid repeating writing the same code, by _encapsulating_ a piece of code that we want to re-use.

Functions have three important features, whether in Processing or P5.js:
1. a name
2. a set of arguments (optional)
3. a return value (optional)
 
```
// in Processing:
void doNothing() {

}
```
```
// in P5.js:
function doNothing() {

}
```

This is a valid but useless function, it has a name, no arguments, no return value.

```
// in Processing:
void doSideEffects() {
  int num = 10;
  println("this function prints some text and creates a variable num with value " + 10);
}
```
```
// in P5.js:
function doSideEffects() {
  var num = 10;
  console.log("same as above, for P5.js");
}
```

## Examples

## Reading

## Homework

Using map() and random() with functions
