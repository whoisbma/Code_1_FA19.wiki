## Topics

* Vectors review - a geometric object with a direction and a magnitude
* Vector addition, subtraction, multiplication, division
* Vector magnitude and normalization
* Static PVector methods (e.g. `PVector.add()` - [link to reference](https://processing.org/reference/PVector_add_.html))
* `constrain()`
* Vectors for position, velocity, acceleration
* Using forces, incorporating mass, un-incorporating mass from 'gravity' force
* Bouncing balls, attractors, mutually gravitational masses, flocking

## Reference 

* [PVector Tutorial](https://github.com/whoisbma/Code_1_FA19/tree/master/w11_vectors)
* [Daniel Shiffman video playlist on vectors](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZwSmtE13iJBcoI-r4y7iEc)

## Reading

Read the first two chapters of Daniel Shiffman's _The Nature of Code,_ following along with each of the examples. If you can, read the third and fourth chapters as well - the fourth should actually be somewhat of a review from Code 1 and is a great chance to have a solid recap. I highly recommend reading the entire book at some point.

* Chapter 1: Vectors - https://natureofcode.com/book/chapter-1-vectors/
* Chapter 2: Forces - https://natureofcode.com/book/chapter-2-forces/
* Chapter 3: Oscillation - https://natureofcode.com/book/chapter-3-oscillation/
* Chapter 4: Particles - https://natureofcode.com/book/chapter-4-particle-systems/ 

No need for Discussion Board comments this week.

## Nature of Code Contributed Examples

_The Nature of Code_ book includes a large number of sample sketches that you can access in Processing. If you didn't do so in class already, go to the Processing "Tools" menu and select "Add Tool". From there, select the "Examples" tab, select "The Nature of Code", and press Install. From there you will be able to access the Nature of Code contributed examples from the Processing Examples menu in the File menu.

## Examples

The examples we went through in class are up in the repo here: [https://github.com/whoisbma/Code_1_FA19/tree/master/w11_vectors](https://github.com/whoisbma/Code_1_FA19/tree/master/w11_vectors)

## Homework

Please continue with and submit your in-class work. If you missed class, go back to an earlier class game sketch  (or just write a new simple game sketch) and replace any position or velocity variables with vectors. Add an acceleration vector and the addForce() method seen in the examples, and modify your sketch to add an acceleration force based on some criteria. Use forces to make certain objects follow others - for example a zombie game where the player has to get away from slowly advancing enemies, or a game where a dropped piece of food suddenly attracts a bird that eats it.