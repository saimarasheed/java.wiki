## Q.No 1: What is class in java?

A class, in the content of java , are templates that are used to create objects, and to define data types and methods. Core properties include the data types and methods that may be used by the objects. All class objects should have the basic class properties. Classes are categories, and objects are items within each category.
parts of a classes

*** modifier **

*** class name **

*** keywords**

*** class body**

*** curly brackets{}**

## Q.No 2: Difference between local and class variables.

there are lot of difference between local and class variables in java.class variables belongs to whole class and local variable varies in scope and value.

A local variable is typically used in a method, and has only local scope. class variables are shared among all instances of a class.

## Q.No 3: What is constructor in java?

constructor in java is a special type of method that is used to initialize the objects.

java constructor is invoked at the time of object creation.At constructor the values i.e provides data for the objects that why it is known as constructor.

**Rules for the creating java constructor**

1. constructor name must be same as its class name.

1. constructor must have no explicit return type.

**Types of java constructor**

1. default of java constructor
1.  
1. Parameterized constructor

## Q.No 4: What is getter and setter?

the public setX() and getX() methods are the access point of the instance variable of the class.Normally, these are referred as getter and setter. Therefore any class that wants to access the variables should access them through these getter and setter.

## Q.No 5: What are java access modifiers?  

java has a numbers of access modifiers to set access levels for classes, variables, methods and constructor.

**The four access levels are:**

1. visible to the package (default)

1. visible to the class only (private)

1. visible to the word (public)

1. visible to the package and all subclasses (protected)

**Default Access Modifier **

default access modifier means we do not explicitly declares an access modifier for a class, field, methods, etc.

**Private Access Modifier**

methods, variables and constructor that are declared private can only be accessed within the declared class modifier.

**Public Access Modifier**

a class, method, constructor, interface, etc declared public can be accessed from any other class belonging to the java universe.

**Protected Access Modifier**

variables, methods and constructors which are declared protected in a superclass can be accessed only by the subclasses in other package or any class within the package of the protected member's class.
