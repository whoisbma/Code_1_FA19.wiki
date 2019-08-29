## Topics:

* Class intro, syllabus, expectations
* What is code, what is programming?
* Brief aside on history of computing: Alan Turing, Charles Babbage, Ada Lovelace
* Islamic tile art & Sol Lewitt programmer/computer drawing exercise (source: [Ramsey Nasser](http://nas.sr/))
* What is Processing / P5? What is open source software?
* Canvas, coordinate system, pixels, sequential execution
* Simple drawing functions that take coordinates and dimensions as arguments - `rect()`, `ellipse()`, `line()`, `triangle()`
* Functions that take colors as arguments - `fill()`, `stroke()`, `background()`
* System variables - `mouseX`, `mouseY`, `width`, `height`
* Using `setup()` and `draw()`
* Printing to console - `println()`, `console.log()`
* Simple math operators - `+`, `-`, `*`, `/`
* Using `//` for code comments
* Mapping values from one range to another with `map()`
* Getting random values with `random()`

## Review

The updated syllabus is online [here](https://docs.google.com/document/d/17LpMR6nGyghVZiUxaiFLMTSerWxXGJDiA0tIZBVFw0k/edit?usp=sharing) - please make sure you review it thoroughly, especially if you missed the first class.

If you don't remember what the functions and commands above are or how to use them, look for them on the [Processing](https://processing.org/reference/) or [P5.js reference](https://p5js.org/reference/) pages.

If you're feeling a little lost about these intro topics, or missed the first class, these videos will get you up to speed. Feel free to use either the Processing IDE or the P5js web editor but please give them both a try.

If you are using the [p5.js web editor](https://editor.p5js.org/), follow along with these videos:
- https://youtu.be/yPWkPOfnGsw
- https://youtu.be/MXs1cOlidWs
- https://youtu.be/c3TeLi6Ns1E
- https://youtu.be/riiJTF5-N7c
- https://youtu.be/LuGsp5KeJMM
- https://youtu.be/xJcrPJuem5Q
- https://youtu.be/RnS0YNuLfQQ

If you are using the [Processing IDE](https://processing.org/download/), follow these videos:
- https://youtu.be/a562vsSI2Po
- https://youtu.be/5N31KNgOO0g
- https://youtu.be/o8dffrZ86gs
- https://youtu.be/ibW4oA7-n8I

The content of the videos is slightly different, but you should be able to apply the lessons of either to both programming environments (Processing or P5.js).

The differences between Processing and P5.js that we've covered so far include things like:
* Slightly different rules about syntax. For example, javascript doesn't require the use of semicolons to end lines of code.
* Somewhat different rules about what can go where - for example, putting a `background()` function outside of `setup()` or `draw()`. 
* Processing sets the canvas size with `size(500, 500);` while P5.js uses `createCanvas(500, 500);` to get the same effect. 
* How to write the setup and draw functions - Processing uses "void", P5.js uses "function".

Other than that, everything is so far exactly the same. 

## Resources 

* [Some excellent long form reading on the question of what is code exactly](https://www.bloomberg.com/graphics/2015-paul-ford-what-is-code/)
* [A collection of interesting projects made with Processing](https://processing.org/exhibition/)
* [A (wacky) video from the late 80s demonstrating some early connections between art and computing](https://youtu.be/ynTIY7AdKqo)

## Examples

Please see the 5 sketches posted here - [https://github.com/whoisbma/Code_1_FA19/tree/master/w01_intro](https://github.com/whoisbma/Code_1_FA19/tree/master/w01_intro) - note that these are written for Processing. Remember that if you want to run them in P5.js, you'll have to change the setup() and draw() functions, size(), and any use of println().

## Reading

Read chapter 1 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.  

## Homework

Pick one of the Islamic tile art or Sol Lewitt or other examples we used in class, posted here below (right click to get to the original image size URL), or find some other art or visuals that you are interested in. Mondrian would be a good example as well. Use P5js or Processing drawing functions to attempt to reproduce the work. Try to use some drawing functions we didn't use in class that you can find on the reference pages, like `arc()`, and add some color too because why not?

One important recommendation that I have is: for anything that has rectangles at weird angles, try using `line()` with `strokeWeight()` for now, rather than getting into rotations right away.

Make sure all of this is inside the program's `draw()` function - this is because the final step is to do something that will create some kind of dynamic animation over time. This could be using mouse positions with `mouseX`, `mouseY`, mapping some value, using `random()`, or anything else that you can discover. Make it your own and have fun with it. 

Paste your code and comments directly into the assignment body area in canvas. This is due noon before next class on the following Wednesday.

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/1.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/2.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/3.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/4.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/5.jpg" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/6.jpg" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/7.jpg" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/8.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/9.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/10.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/11.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/12.png" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/13.jpg" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/14.jpg" alt="drawing" width="200"/>

<img src="https://raw.githubusercontent.com/whoisbma/Code_1_FA19/master/assets/15.jpg" alt="drawing" width="200"/>