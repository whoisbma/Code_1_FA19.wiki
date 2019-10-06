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




avoid repeating yourself! the goal for arrays. 

data storage --> variables - integers floats chars booleans
data can also be stored in "collections" of variables.

array is kind of a list. we access the values in the list by providing 
an "index" value.

// processing no go
{ 'a', 10, 10.04, false }
// processing needs to know what type of values are stored in an array.
{ 10, 100, 10000, 9942983 }
{ 2.32, 9.91, 92.1 }
{ "hello", "i", "am", "array" } 

javascript doesn't enforce this

arrays have "properties" like "length". we access them through the "dot operator."
myInts.length 
it returns the total size of the array. convenient for loops.

initializer list - telling the array exactly what's in it. 
int[] myInts = {0, 1, 2, 3, 4};
this is not optimal for us usually.

HSB color mode

changing sin output from -1 to 1 to 0 to 1.

ball "race"

bouncing balls

2d loops to fill 2d data

data dimensions are only for you to think about how you want to organize the same information

converting 1d to 2d dimensions and vice versa

sketch started in class - game with array data


## Resources

* [Processing array tutorial](https://processing.org/tutorials/arrays/)
* [What is an array? (Dan Shiffman with Processing)](https://youtu.be/NptnmWvkbTw)
* [Using arrays (Dan Shiffman with Processing)](https://youtu.be/47JBVxCWXJA)
* [What is an array? (Dan Shiffman with P5.js)](https://youtu.be/VIQoUghHSxU)
* [Arrays and loops (Dan Shiffman with P5.js)](https://youtu.be/RXWO3mFuW-I)
* [Javascript array guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) - this is a more in-depth explanation of arrays in Javascript than we have done in Processing. Javascript arrays are a kind of complicated topic that we won't be covering in detail in Code 1 so feel free to dive in if you are pursuing P5.js. 
* [Using the modulo operator](https://youtu.be/r5Iy3v1co0A)


## Reading

## Homework

## Extra Credit

[Manfred Mohr exhibition at Bitforms](https://mailchi.mp/bitforms/i-can-trust-the-machine?e=8b4e4fd428)

[Press release](https://bitforms.art/exhibitions/mohr-2019/pr)

[Exhibition page](https://bitforms.art/exhibitions/mohr-2019)

[I can trust the machine](https://vimeo.com/360846945)