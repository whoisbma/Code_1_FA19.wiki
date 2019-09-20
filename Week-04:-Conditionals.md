## Topics

* Canvas [translation](https://processing.org/reference/translate_.html), [rotation](https://processing.org/reference/rotate_.html), [scaling](https://processing.org/reference/scale_.html), [pushMatrix](https://processing.org/reference/pushMatrix_.html) and [popMatrix](https://processing.org/reference/popMatrix_.html)
* [Drawing graphics with matrix transform operations](https://processing.org/tutorials/transform2d/)
* [Boolean values](https://processing.org/reference/boolean.html) and expressions (true and false)
* Conditional expressions with [if statements](https://processing.org/reference/if.html)
* Logical operators
  * [! (logical NOT)](https://processing.org/reference/logicalNOT.html)
  * [&& (logical AND)](https://processing.org/reference/logicalAND.html)
  * [|| (logical OR)](https://processing.org/reference/logicalOR.html)
* Relational operators
  * [!= (inequality)](https://processing.org/reference/inequality.html)
  * [< (less than)](https://processing.org/reference/lessthan.html)
  * [<= (less than or equal to)](https://processing.org/reference/lessthanorequalto.html)
  * [== (equality)](https://processing.org/reference/equality.html)
  * [\> (greater than)](https://processing.org/reference/greaterthan.html)
  * [\>= (greater than or equal to)](https://processing.org/reference/greaterthanorequalto.html)
* Time functions (e.g. making timers and drawing clocks) - [millis()](https://processing.org/reference/millis_.html), [second()](https://processing.org/reference/second_.html), [minute()](https://processing.org/reference/minute_.html), [hour()](https://processing.org/reference/hour_.html)
* Using [dist()](https://processing.org/reference/dist_.html), [map()](https://processing.org/reference/map_.html), [random()](https://processing.org/reference/random_.html) with conditionals and matrix transformations
* Making a simple game with everything we've done so far

(Find the p5.js versions on [https://p5js.org/reference/](https://p5js.org/reference/), they're the same.)

## Review

These are just a couple of quick notes for your reference.

#### Coordinate System Translation

* `translate(x, y)` moves the whole coordinate system. x, y becomes the new 0, 0.
* `scale(n)` scales up/down the coordinate system. 1 is default.
* `rotate(t)` rotates the coordinate system around its origin (0,0). it takes an angle value in radians (PI based), which can be converted from degrees with `radians()`
* `pushMatrix()` - telling computer to remember the current coordinate translation. 
* `popMatrix()` - restores the last remembered coordinate translation (every pushMatrix needs a corresponding popMatrix and you can 'nest' matrix pushes and pops inside one another)

#### Conditionals

* `if (condition) {}` (checks a condition), 
* `else if {}` (checks a subsequent condition after `if` - can have as many as you like), 
* `else {}` (if no `if` conditions are met)

A simple example and how it might look in code:

```
// question: should i take an umbrella to work today?
// - if its raining, i should take an umbrella.
// - or, if it looks cloudy, i should an umbrella.
// - otherwise, don't take an umbrella. 

if (isRaining == true || looksCloudy == true) {
  takeUmbrella();
  goToWork();
} else {
  goToWork();
}
```

* `=` assignment operator
* `==` comparison operator
* `!=` not equals
* `!` not
* `>` greater than
* `<` less than
* `>=` greater than or equal to
* `<=` less than or equal to
* `&&` AND operator 
* `||` OR operator

Note - `if (isRaining)` is the same as `if (isRaining == true)` and `if (!isRaining)` is the same as `if (isRaining != true)`

## Reference

Dan Shiffman videos on conditionals and booleans, there are more in P5.js but it's the same idea. Please review if you're feeling unsure about the key material.
 
P5.js:
* Introduction to Conditional Statements - [https://youtu.be/1Osb_iGDdjk](https://youtu.be/1Osb_iGDdjk)
* The Bouncing Ball - [https://youtu.be/LO3Awjn_gyU](https://youtu.be/LO3Awjn_gyU)
* Else and Else if, AND and OR - [https://youtu.be/r2S7j54I68c](https://youtu.be/r2S7j54I68c)
* Transformations Pt.1 (Translate, Rotate, Push/Pop) - [https://youtu.be/o9sgjuh-CBM](https://youtu.be/o9sgjuh-CBM)
* Transformations Pt.2 (Scale) - [https://youtu.be/pkHZTWOoTLM](https://youtu.be/pkHZTWOoTLM)
* Transformations Pt.3 - [https://youtu.be/IVMvq9rd8dA](https://youtu.be/IVMvq9rd8dA)

Processing:
* Boolean Expressions - [https://youtu.be/wsI6N9hfW7E](https://youtu.be/wsI6N9hfW7E)
* If, Else If, Else - [https://youtu.be/mVq7Ms01RjA](https://youtu.be/mVq7Ms01RjA)
* Logical Operators: AND, OR - [https://youtu.be/9857701OsDE](https://youtu.be/9857701OsDE)
* Boolean Variables - [https://youtu.be/_NJqfZUQ3i4](https://youtu.be/_NJqfZUQ3i4)
* The Bouncing Ball - [https://youtu.be/YIKRXl3wH8Y](https://youtu.be/YIKRXl3wH8Y)

## Examples

Example code is contained here, code from class has been elaborated on. [https://github.com/whoisbma/Code_1_FA19/tree/master/w04_conditionals](https://github.com/whoisbma/Code_1_FA19/tree/master/w04_conditionals)
Try to make sure you go through everything.

## Reading

Read chapter 4 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

There are _THREE_ code sketches due for next class. Review the example Processing sketches and submit the sketches on canvas the same way as [last week](https://github.com/whoisbma/Code_1_FA19/wiki/Week-03:-Functions). If you're still having problems, let me know.

1. Look at the examples that create different kinds of visual patterns, [here](https://github.com/whoisbma/Code_1_FA19/blob/master/w04_conditionals/w04f_simplePattern/w04f_simplePattern.pde) and [here](https://github.com/whoisbma/Code_1_FA19/blob/master/w04_conditionals/w04g_matrixPattern/w04g_matrixPattern.pde). Also, recall that the [bouncing ball](https://github.com/whoisbma/Code_1_FA19/blob/master/w04_conditionals/w04j_bouncingBall/w04j_bouncingBall.pde) code we did was very easily converted to something that generated visual patterns instead of simulating physical behavior. For your first sketch, create your own conditional and/or matrix transformation based pattern generator. Use `map()`, `dist()`, and `random()` to create dynamic effects based on different values and parameters. Try using `saveFrame()` to save a screenshot if you like it.
2. Look at the [clock example](https://github.com/whoisbma/Code_1_FA19/blob/master/w04_conditionals/w04h_timer/w04h_timer.pde) from class. Create a sketch that makes your own representation of a clock, using `second()` `minute()` and `hour()`. Use color, sizes, positions, `map()` and matrix transformations and whatever else you would like. It doesn't need to obviously be a clock, it can be abstract, but it should make sense when you explain it.  
3. Submit the "game" you started in class - you can continue to work in groups or start something new. It can be broken, it can be dumb, but try to have a goal in mind and try to make it happen. Look at the elaborated example from in class, [here](https://github.com/whoisbma/Code_1_FA19/blob/master/w04_conditionals/w04k_simpleGame/w04k_simpleGame.pde) for inspiration. Try to do things like clicking on buttons or balls or rectangles, try checking distances, try using timers, and use conditionals to create behavior. This "game" code doesn't need to be working perfectly, but you need to submit something for next week. Extra credit if it works well.

