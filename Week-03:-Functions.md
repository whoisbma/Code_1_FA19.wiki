## Topics

* What is a function? Why use them?
* Processing/P5js functions vs. user-defined functions
* Arguments and parameters
* Return values
* Function scope
* Function overloading
* dist() - [Processing](https://processing.org/reference/dist_.html), [P5.js](https://p5js.org/reference/#/p5/dist)
* Binary, hexadecimal

## Review

Just as creating variables can help prevent us from needing to hard-code values all over our application, writing functions can also help us avoid repeating writing the same code, by _encapsulating_ a piece of code that we want to re-use.

### Defining Functions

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
  println("this function creates an integer with value " + 10);
}
```
```
// in P5.js:
function doSideEffects() {
  var num = 10;
  console.log("same as above, for P5.js");
}
```

This function only has side effects - it takes no arguments and returns no value.

```
// in Processing:
void printSomeNums(int a, int b, int c) {
  println(a + " " + b + " " + c);
}
```
```
// in P5.js:
function printSomeNums(a, b, c) {
  console.log(a + " " + b + " " + c);
}
``` 

This function takes three arguments - three integers in Processing, and three vars with implicit type in P5.js. This means that if you call printSomeNums in Processing and pass in floats or other variables, Processing won't run your code. However, P5.js will accept anything in the function, because type is inferred by the system. This means the function may not behave the way you want it to. This may or may not be better than having it not work at all, depending on your programming style and what you're trying to do.

```
// in Processing:
float addTwoNumbers(float n1, float n2) {
  return n1 + n2;
}
```
```
// in P5.js:
function addTwoNumbers(n1, n2) {
  return n1 + n2;
}
```

This function has two arguments and it returns their sum. Notice that in Processing you have to replace `void` with the return type, which is a float here. In P5.js, all you need to do is add the return line inside the code, you don't have to change anything else.

### Function Overloading

In both Processing and P5.js, you can create multiple function definitions with the same name, provided that they each have a different function signature. This will most often mean a different number of arguments. This is how Processing/P5.js functions that expect a color value can accept different numbers of arguments to do different things:

```
fill(255); // fill white
fill(255, 50); // fill white with alpha 50
fill(255, 0, 255); // fill magenta
fill(0, 255, 0, 150); // fill green with alpha 150
```

In Processing these would be defined in a way that might look something like this:

```
void fill(float greyscale) {
  // do processing stuff to change the fill
}

void fill(float greyscale, float alpha) {
  // do processing stuff to change the fill
}

void fill(float r, float g, float b) {
  // do processing stuff to change the fill
}

void fill(float r, float g, float b, float a) {
  // do processing stuff to change the fill
}
```

#### Equality vs. Assignment Operators

We're a little ahead of schedule here, but since we've been doing some basic conditionals in class, it's important to recognize the difference between the two operators that use the equal sign. 

```
// Processing:
int num = 10; // this assigns the value of 10 to the variable 'num'
num == 10; // this will not assign anything, 
// but it will resolve to a boolean 'true', because 
// 'num' and 10 represent the same value. it could 
// be assigned like this:
boolean numIsTen = num == 10; // now numIsTen will be set to 'true'.

// P5.js - same idea:
var num = 10; // num is 10
var numIsTen = num == 10; // numIsTen is 'true'.
```

### Designing Programs

An example in class used the metaphor of a light switch in some code, by drawing a circle "button" that changed the background color when clicked on. We did this two different ways - one by storing a variable that we used to pass to the `background()` function, and one by storing a boolean that stored the "state" of the button (i.e. on or off, true or false), then checking its value in order to draw different background colors. This is just a small taste of the kinds of software design decisions you'll be making when writing programs, and the most important thing to remember is that there are endless numbers of ways to accomplish something - the way you choose should be something that helps you the programmer reason about and work with whatever you're doing effectively.

## Reference

Go over these videos if you're feeling at all confused about defining and using functions:

* [Daniel Shiffman Processing functions video](https://youtu.be/zBo2D3Myo6Q)
* [Daniel Shiffman P5.js functions video 1](https://youtu.be/wRHAitGzBrg)
* [Daniel Shiffman P5.js functions video 2](https://youtu.be/zkc417YapfE)
* [Daniel Shiffman P5.js functions video 3](https://youtu.be/qRnUBiTJ66Y)

This material isn't necessary for the class but for anyone that wants to review counting systems and binary, check this out: [https://youtu.be/L2zsmYaI5ww](https://youtu.be/L2zsmYaI5ww) - it also has the conversion trick that T showed us at the end of class.

## Examples

Example code is contained here, with some stuff from class and more: [https://github.com/whoisbma/Code_1_FA19/tree/master/w03_functions](https://github.com/whoisbma/Code_1_FA19/tree/master/w03_functions)

## Reading

Read chapter 3 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

There are **two** separate programs due this time for homework! This time, instead of copying the code directly into the canvas submission field, I want you to upload each file to the page. 

In Processing its easy, just grab the .pde file from your computer to upload. 

In P5.js, you'll need to create an account on the P5.js web editor which should then allow you to save .js files to your computer by entering the "File" menu on the top left and then pressing "Download". You can then post the code inside the zip folder called "sketch.js" to canvas. Alternatively, use the "Share" button and post the "Edit" url to canvas. Either way is fine. 

If you have any trouble with submitting the homework in this way, let me know, because we didn't go over it in class. 

For the two programs, do the following:
 
1. Look at the examples [w03b_arguments](https://github.com/whoisbma/Code_1_FA19/blob/master/w03_functions/w03b_arguments/w03b_arguments.pde) and [w03c_arguments_2](https://github.com/whoisbma/Code_1_FA19/blob/master/w03_functions/w03c_arguments_2/w03c_arguments_2.pde). See how the face program from last week has now been encapsulated so that it can be given x and y arguments and redrawn as many times as the client would like. Do something similar - create your own collection of drawing functions and encapsulate it into a function that can be repeated. Experiment with different kinds of function signatures and arguments to allow the user to have as much control over the function as you see fit.
2. See the button examples from class [here](https://github.com/whoisbma/Code_1_FA19/blob/master/w03_functions/w03e_button1/w03e_button1.pde) and [here](https://github.com/whoisbma/Code_1_FA19/blob/master/w03_functions/w03f_button2/w03f_button2.pde) - use them as the foundation to make some kind of user interface. Make multiple buttons that maintain state to create different kinds of behavior in your sketch - changing colors of drawings, changing animations, whatever you can think of.

