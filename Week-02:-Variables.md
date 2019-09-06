## Topics

* What is data? 
* Data types in Processing vs. P5.js
* Creating variables
* Changing types (casting)
* Arithmetic operators
* Incrementing/decrementing variables
* Additional drawing functions
* Using `map()` and `random()` with variables
* Mouse input with `mousePressed` bool, `mousePressed()` event
* Conditionals preview
* Matrix transformation preview

## Review

Jon Beilin taught this class. Thanks, [Jon Beilin](https://www.jonbeilin.com/).

Dan Shiffman videos:

* [Variables in Processing](https://youtu.be/B-ycSR3ntik)
* [Incrementing variables in Processing](https://youtu.be/rZ36BzXFT6Q)
* [Variables in P5.js](https://youtu.be/Bn_B3T_Vbxs)
* [map() in P5.js](https://youtu.be/nicMAoW6u1g)
* [random() in P5.js](https://youtu.be/nfmV2kuQKwA)

A guide on interactivity in Processing, you can ignore the keyboard parts for now: [https://processing.org/tutorials/interactivity/](https://processing.org/tutorials/interactivity/)

The main difference between Processing and P5.js for this week is that Java (Processing) is a strongly typed language, and Javascript (P5.js) is not. This means that when you create a variable in Processing, you need to explicitly say what type of variable you are creating - an integer, float, char, String, boolean, etc. In P5.js all you need to say is that you're creating a variable and then assign the value, and Javascript will figure out itself how to store that data in memory.

#### Processing types:
 
* [integer](https://processing.org/reference/int.html)
* [float](https://processing.org/reference/float.html)
* [boolean](https://processing.org/reference/boolean.html)
* [char](https://processing.org/reference/char.html)
* [String](https://processing.org/reference/String.html)

Notice that `String` has a capital "S". This indicates that this data type is a little different than the others. Keep this in mind for later and we'll find out why in a couple of weeks.

#### P5.js types:

* [var or let](https://p5js.org/examples/data-variables.html)
* [variable scope](https://p5js.org/examples/data-variable-scope.html)

`var` and `let` aren't interchangeable, but it's fine to use either right now.

## Examples

In-class sketches provided by Jon Beilin are up here: [https://github.com/whoisbma/Code_1_FA19/tree/master/w02_data](https://github.com/whoisbma/Code_1_FA19/tree/master/w02_data)

## Reading

Read chapter 2 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page. 

## Homework

Check out the example I added found here: [https://github.com/whoisbma/Code_1_FA19/blob/master/w02_data/w02g_hw_example/w02g_hw_example.pde](https://github.com/whoisbma/Code_1_FA19/blob/master/w02_data/w02g_hw_example/w02g_hw_example.pde)
Make sure you can follow what's going on. Ask questions on the help board or go back and review the reference if you see anything you don't understand.

Once you've read through that code, create your own interactive, parameterized scene. Like the example, your scene should:

* draw a scene with Processing's drawing functions _(the example uses ellipses, arcs, lines and more)_
* store data pertinent to your drawing functions in named variables _(the example uses variables like faceX and faceY to store x and y coordinates)_
* change the value of variables based on mouse or other input _(the example uses the mousePressed() event to change some variables used for drawing size and color)_

The scene doesn't strictly need to be obviously representational like the example, but it shouldn't look just random. Keep going with some algorithmic art references as a starting point. Check out artist [Vera Molnar](https://en.wikipedia.org/wiki/Vera_Moln%C3%A1r) for some new ideas. Otherwise, think about doing a character, a landscape, a still life, or something abstract.

Use either Processing or P5.js again and paste your code directly into Canvas again.

------

Some Vera Molnar works from this tweet by Zach Lieberman: [https://twitter.com/zachlieberman/status/1169746686958174208](https://twitter.com/zachlieberman/status/1169746686958174208)

![](https://github.com/whoisbma/Code_1_FA19/blob/master/assets/w2/vm1.jpeg?raw=true)

![](https://github.com/whoisbma/Code_1_FA19/blob/master/assets/w2/vm2.jpeg?raw=true)

![](https://github.com/whoisbma/Code_1_FA19/blob/master/assets/w2/vm3.jpeg?raw=true)
