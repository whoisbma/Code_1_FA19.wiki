## Topics

* [Classes](https://processing.org/reference/class.html) and Objects (instances of classes)
* Constructors, member variables, functions/methods
* Dot operator, `this`, `new` 
* Using objects in arrays
* Bouncing ball as a class vs. as a collection of independent data
* Dynamic vs. non-dynamic collections
* [ArrayLists](https://processing.org/reference/ArrayList.html)
* Particle systems
* Why use objects/classes?

## Review

#### Using classes and objects

The purpose of a class is to serve as a template used to create "instances" of objects. Objects can have their own data (i.e. class variables, AKA fields or member variables) and their own functionality (class functions, AKA methods).

All classes need to be defined before they can be used to instantiate objects. The definition of classes should at minimum establish the following:
* class name
* class variables
* class constructor
* class functions

```
// class name--------------------------------------------
class MyClass {
  // class variables-------------------------------------
  // objects get their own copy of class member variables.
  int myInt;
  float myFloat;

  // class constructor-----------------------------------
  MyClass() {
    // the special "constructor" function gets called automatically 
    // whenever an object of this class is created.
    // the name of the constructor is the name of the class, and
    // there is no return type.
    // just as with any other function, constructors can take arguments 
    myInt = 10;
    myFloat = 9.99;
  }

  // class functions-------------------------------------
  void myFunction() {
    // class functions are used to hold some class-specific behavior 
    // that can be accessed by every object instance.
    println(myInt + myFloat);
  }
}
```

Once a class has been defined, you can use it to create object instances. These can be as individual objects defined as a single variable, or collections of objects in arrays or ArrayLists. Aside from needing to call a constructor and use the `new` keyword, this basically is the same idea as creating any variable.

```
// creating two objects of type ClassName
MyClass myObject1 = new MyClass();
MyClass myObject2 = new MyClass();

// creating an array of 5 ClassName objects
MyClass[] myArray  = new MyClass[5];
for (int i = 0; i < arrayOfObjects.length; i++) {
  myArray[i] = new MyClass();
}

// creating an ArrayList that will store ClassName objects, then add one object
ArrayList<MyClass> myArrayList = new ArrayList<MyClass>();
myArrayList.add(new MyClass());
```

In order to use objects that you've instantiated, their class methods or variables should be used in the sketch somehow.

```
void draw() {
  // calling a class method of one object
  myObject1.myFunction();

  // printing a field value of another
  println(myObject2.myInt);

  // calling a class method on all the objects in the array
  for (int i = 0; i < myArray.length; i++) {
    myArray[i].myFunction();
  }

  // calling a class method on all the objects in an ArrayList
  for (int i = 0; i < myArrayList.size(); i++) {
    MyClass temp = myArrayList.get(i);
    temp.myFunction();
  }

  // a 'range-based loop', another way to access all elements of 
  // a higher level collection type like ArrayLists:
  for (MyClass temp : myArrayList) {
    temp.myFunction();
  }
}

``` 

The basic benefits of using classes and objects is to package both data and functionality in an abstraction, like "Ball" or "Particle". This is a very powerful tool and makes reasoning about complicated programming tasks much easier than dealing with basic data types only.

#### Using ArrayLists

In Processing, ArrayLists are a higher-level type of data structure than an array. The main difference is that we can use an ArrayList without explicitly declaring how many elements it can store - it's dynamic: it grows and shrinks according to what's been added to it. 

ArrayLists are a kind of templated structure - this means that when creating them, the programmer will need to tell the computer what kind of object type it should store.

```
// create an arraylist that holds objects of class ObjectType
ArrayList<ObjectType> myArrayList = new ArrayList<ObjectType>();
```

The main ArrayList functionality can be seen in three functions:

`add(objectInstance)` - takes as an argument an instance of the class it is intended to store
`remove(index)` - takes the index of the element to remove
`get(index)` - returns the object at the index position supplied

Because arraylists are flexible in size, the programmer can use them to store dynamically increasing or decreasing amounts of object instances, making them a perfect candidate for holding the particles in a particle system, along with countless other possible uses.

## Resources

[Object-oriented programming tutorial](https://processing.org/tutorials/objects/)

Processing videos:

* [Daniel Shiffman playlist on objects and classes in Processing](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bb7z2IJaTlzwzIg_5yvL4i)
* [Arrays of objects in Processing](https://youtu.be/-sSRHRfK2EU)
* [Particle Systems](https://youtu.be/vdgiqMkFygc)
* [ArrayLists in Processing](https://youtu.be/HnSJZ4qTcwY)
* [Deleting objects from ArrayLists](https://youtu.be/IsdZKG9wyBc)
* [Particle system class](https://youtu.be/krRpZFU6rSI)

P5.js videos:

* [Objects in P5.js](https://youtu.be/-e5h4IGKZRY)
* [Objects and javascript arrays in p5.js](https://youtu.be/fBqaA7zRO58)

## Examples

## Reading

Read chapter 7 of FORM + CODE and post a short (~100 word) reading response to the discussion board in Canvas. I will link to the PDF and the discussion board in the Canvas assignment page.

## Homework

Pick an old homework sketch and convert it to use classes.
Particle system to simulate some natural behavior.
Extra credit from last week still valid

