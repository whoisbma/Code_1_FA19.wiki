## Topics

* Git and Github review
* [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) format for Github README.md files
* [.gitignore](https://help.github.com/en/github/using-git/ignoring-files) files
* What are [libraries](https://processing.org/reference/libraries/)?
* [Open source software](https://en.wikipedia.org/wiki/Open-source_software)
* Using the [Sound](https://processing.org/reference/libraries/sound/index.html) included library
* Using the [Minim](http://code.compartmental.net/tools/minim/) contributed library
* `this` as an instance of `PApplet`

## Review

One quick note on the [SoundFile](https://processing.org/reference/libraries/sound/SoundFile.html) object - notice that the constructor requires you to pass `this` to it. This represents an instance of PApplet (Processing Applet) class. All of the code we write in Processing is actually a part of this class. 

Passing a `PApplet` instance in the form of `this` is a fairly common occurrence in Processing libraries. 

#### Sound resources:

* [https://freesound.org/](Freesound.org) - find audio you can use in your projects here
* [https://www.bfxr.net/](BFXR) - simple sound effect synthesizer
* [https://jfxr.frozenfractal.com/](JFXR) - a follow up to BFXR

#### Artists & projects with interesting use of audio:

* [Ryoji Ikeda](https://en.wikipedia.org/wiki/Ryoji_Ikeda) - audio/visual artist
  * [The Transfinite](https://www.youtube.com/watch?v=omDK2Cm2mwo)
* [Patatap](https://www.patatap.com/) - a nice web audio/visual sampler
* [Toshio Iwai](https://en.wikipedia.org/wiki/Toshio_Iwai) - interactive artist
  * [Collection of works](https://youtu.be/UYeFf5a671o)
  * [Electroplankton (Nintendo DS)](https://youtu.be/ttFoK8BTXM4)
* [Daito Manabe's electric stimulus](https://youtu.be/pLAma-lrJRM)
* [R. Luke Dubois' Kiss](https://vimeo.com/13792228)
* [Glen Forrester's GNILLEY](https://youtu.be/QYPwYfbi8jA) - a good example of using sound as an input

## Reference

Sound in Processing:

* [Processing sound tutorial](https://processing.org/tutorials/sound/)
* Note: there isn't a good video series for sound in Processing, so please check the P5.js videos linked below, the concepts are the same in Processing.

Sound in P5.js:

* [p5.sound library reference](https://p5js.org/reference/#/libraries/p5.sound)
* [p5.sound examples](https://p5js.org/examples/)
* [Comprehensive Daniel Shiffman sound tutorial playlist](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW)

## Examples

See the examples [here](https://github.com/whoisbma/Code_1_FA19/tree/master/w09_sound). All but the last example are Sound library examples found in the Processing Examples menu. These are the ones particularly relevant to this week's work - microphone input and sample playback. There are lots of synthesis examples to look at too but I didn't include them in this repo as its a little bit of peripheral to the main idea here.

The last example, [w09e_classesAndSound](https://github.com/whoisbma/Code_1_FA19/tree/master/w09_sound/w09e_classesAndSound), uses the SoundFile class with a custom Ball class. You don't have to give your custom classes their own SoundFile object, you could manage things separately as per the w09c_keyboard example, or maybe create a custom SoundManager class that maintains all your SoundFile objects, but its something that might make sense to you based on what you're doing. Notice that in the class we have to accept a `PApplet` object in the Ball constructor, which is the `this` value that gets passed in from the main sketch. We need it in order to pass it to the SoundFile constructor.  

## Reading

Please read this [Processing sound tutorial](https://processing.org/tutorials/sound/), also linked above. No discussion board needed this week but this is important background for how sound works in code.

## Homework

There are two sketches due next week. Post the links to their github repos in Canvas and note the different submission deadline.

1. Add sound to your midterm! Use whichever aspects of the Sound or Minim libraries that you like. This can be as simple as background music, or as complex as fulfilling the requirement of the second sketch, below.
2. [w09e_classesAndSound](https://github.com/whoisbma/Code_1_FA19/tree/master/w09_sound/w09e_classesAndSound) acts as a kind of random composition generator - creating sounds based on ball objects colliding with the bounds of the canvas. Create your own sketch with audio where a unique composition is created based on user input and/or emergent behavior. 

If you fulfill the requirements of the second sketch in your first, you can just submit the one and it will count for both.

_Extra credit: in either sketch, use the microphone input to affect the state and output of your program._