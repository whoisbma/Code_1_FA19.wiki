## Topics

* Classes vs. Objects
* Constructors, member variables, functions/methods
* Dot operator, `this`, `new` 
* Using objects in arrays
* Bouncing ball as a class vs. as a collection of independent data
* Dynamic vs. non-dynamic collections
* ArrayLists
* Particle systems
* Why use objects/classes?

## Review

The purpose of a class is to serve as a template used to create "instances" of objects. Objects can have their own data (i.e. class variables, AKA fields or member variables) and their own functionality (class functions, AKA methods).

All classes need to be defined before they can be used to instantiate objects.

```
class ClassName {
  // objects can have their own member variables.
  int myClassInt;
  float myClassFloat;

  ClassName() {
    // the special "constructor" function gets called automatically 
      // whenever an object of this class is created.
  }

  void myClassFunction() {
    // this function is some class-specific behavior that will 
      // belong to every object instance.
  }
}
```

Once a class has been defined, you can use it to create object instances. These can be as individual objects defined as a single variable, or collections of objects in arrays or ArrayLists. Aside from needing to call a constructor and use the `new` keyword, this basically is the same idea as creating any variable.

```
// creating two objects of type ClassName
ClassName myObject1 = new ClassName();
ClassName myObject2 = new ClassName();

// creating an array of 5 ClassName objects
ClassName[] arrayOfObjects = new ClassName[5];
for (int i = 0; i < arrayOfObjects.length; i++) {
  arrayOfObjects[i] = new ClassName();
}

// creating an ArrayList that will store ClassName objects, then add one object
ArrayList<ClassName> objectArrayList = new ArrayList<ClassName>();
objectArrayList.add(new ClassName());
```

In order to use objects that you've instantiated, their class methods or variables should be used in the sketch somehow.

```
void draw() {
  // calling a class method of one object
  myObject1.myClassFunction();
  // printing a field value of another
  println(myObject2.myClassInt);

  // calling a class method on all the objects in the array
  for (int i = 0; i < arrayOfObjects.length; i++) {
    arrayOfObjects[i].myClassFunction();
  }

  // calling a class method on all the objects in an ArrayList
  for (int i = 0; i < objectArrayList.size(); i++) {
    ClassName obj = objectArrayList.get(i);
    obj.myClassFunction();
  }
}

``` 

## Resources

Processing:

* [Daniel Shiffman playlist on objects and classes in Processing](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bb7z2IJaTlzwzIg_5yvL4i)
* [Arrays of objects in Processing](https://youtu.be/-sSRHRfK2EU)
* [Particle Systems](https://youtu.be/vdgiqMkFygc)
* [ArrayLists in Processing](https://youtu.be/HnSJZ4qTcwY)
* [Deleting objects from ArrayLists](https://youtu.be/IsdZKG9wyBc)
* [Particle system class](https://youtu.be/krRpZFU6rSI)

P5.js:

* [Objects in P5.js](https://youtu.be/-e5h4IGKZRY)
* [Objects and javascript arrays in p5.js](https://youtu.be/fBqaA7zRO58)

## Examples

## Reading

## Homework