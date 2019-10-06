## Topics

* [Modulo operator](https://processing.org/reference/modulo.html)
* HSB color mode ([Processing](https://processing.org/reference/colorMode_.html), [P5.js](https://p5js.org/reference/#/p5/colorMode) reference)
* Array syntax in [Processing](https://processing.org/reference/Array.html) and [P5.js](https://p5js.org/examples/arrays-array.html)
* Why use arrays?
* Using arrays with loops
* Using dist(), map(), random(), oscillation with arrays
* Multidimensional arrays in [Processing](https://processing.org/tutorials/2darray/) and [P5.js](https://p5js.org/examples/arrays-array-2d.html)
* Simple sin()/cos() mapping
* Loop 1D/2D conversion

## Review

#### Arrays

Arrays are simply lists of data, and allow you to use techniques like loops to access and modify large collections of data without creating individual variables for each one. Just like loops, the main thing you should be thinking about arrays is that they are tools for you to avoid doing repetitive work.

Arrays in Processing are very different from arrays in Javascript. Please see the details in the reference links to understand the differences if you're using P5.js, but the main idea is that in Processing, arrays need to be two critical things:
1. They need to be sized explicitly - their size can't be changed without recreating the array.
2. They can only store values of a single type (ints, floats, Strings, bools etc.)

You access the values stored at the different positions in the array with an index value inside square brackets.
This can be very useful in loops - this way you can loop through all the positions of an array and access the contained values:

```
// create an array of integers with 10 positions
int[] myArray = new int[10];

// loop through every position in the array and 
// set a random number as its value.
for (int i = 0; i < myArray.length; i++) {
  myArray[i] = random(100);
}
```

Also remember that arrays have properties like `length` that can be accessed with the "dot operator." This returns the total size of the array, making determining loop ranges very convenient. We'll see more of the dot operator later in the class.

#### Modulo

The modulo is an arithmetic operator that returns the remainder of a division.

For example, `100 % 100` returns a remainder of 0. `100 % 101` returns a remainder of 1, as does `100 % 1`.

This is extremely useful for doing simple looping of a value, for example a color value starting at zero, incrementing to 255, and then repeating. These two bits of code do the same thing:

```
if (c > 255) {
  c = 0;
} else {
  c++;
}
```

```
c = (c + 1) % 255;
```

Another common usage for the modulo is to do something when a value is at a multiple of a number. For example, change the value of a variable every other frame:

```
if (frameCount % 2 == 0) {
  n = random(100);
}
```

#### Dimensionality

There are a few sketches in the examples that demonstrate converting 1d to 2d dimensions and vice versa. This is can be very useful and is also just a reminder that 1d vs. 2d data doesn't mean the data is actually different. A 2d 10 by 10 loop can fill 100 values, just as a 1d 100 loop can fill the same 100 values. Dimensionality of data is just about organizing it differently. The organization of your data is just a tool for you to use in figuring out the best way for you to organize your program and data.

## Resources

* [Processing array tutorial](https://processing.org/tutorials/arrays/)
* [What is an array? (Dan Shiffman with Processing)](https://youtu.be/NptnmWvkbTw)
* [Using arrays (Dan Shiffman with Processing)](https://youtu.be/47JBVxCWXJA)
* [What is an array? (Dan Shiffman with P5.js)](https://youtu.be/VIQoUghHSxU)
* [Arrays and loops (Dan Shiffman with P5.js)](https://youtu.be/RXWO3mFuW-I)
* [Javascript array guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - this is a more in-depth explanation of arrays in Javascript than we have done in Processing. Javascript arrays are a kind of complicated topic that we won't be covering in detail in Code 1 so feel free to dive in if you are pursuing P5.js. 
* [Using the modulo operator](https://youtu.be/r5Iy3v1co0A)

## Examples

See the examples for this week [here](https://github.com/whoisbma/Code_1_FA19/tree/master/w06_arrays). Please review them thoroughly.

## Reading

Read chapter 6 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

Continue the "game" with arrays that you started in class. The idea is to expand on the idea of the bouncing ball in some way, using lots of game elements managed with arrays of data instead of a single one. If you're struggling to get something working, look back at the old example from week 3 [here](https://github.com/whoisbma/Code_1_FA19/blob/master/w04_conditionals/w04k_simpleGame/w04k_simpleGame.pde) and try to get it working with arrays of targets instead of a single one. Refer to the [bouncing balls example](https://github.com/whoisbma/Code_1_FA19/blob/master/w06_arrays/w06c_bouncingBalls/w06c_bouncingBalls.pde) from this week if you're having trouble.
Some ideas for what you could do for expanded gameplay:
* Have a mouse controlled object that is aiming to "pick up" as many erratically moving objects as possible in a limited amount of time. Picking them up could reduce their radius to zero. 
* Have a keyboard controlled object move around the screen, avoiding bouncing balls. The radius of the balls increases over time. When it finally touches one, the score is based on the amount of time the player survived.

## Extra Credit

There is currently a [Manfred Mohr exhibition at Bitforms](https://mailchi.mp/bitforms/i-can-trust-the-machine?e=8b4e4fd428). Check out the exhibition, document a work you saw there, and create and submit a Processing sketch based on it.

* [Press release](https://bitforms.art/exhibitions/mohr-2019/pr)
* [Exhibition page](https://bitforms.art/exhibitions/mohr-2019)
* [I can trust the machine](https://vimeo.com/360846945)

If you've been missing homework assignments or readings, this is a good opportunity to make up some of the points.