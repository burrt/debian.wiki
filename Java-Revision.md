# Contents

#### Links

* [A summary of the Java tutorial by NTU](https://www.ntu.edu.sg/home/ehchua/programming/java/)
* [Java 8 tutorial](https://docs.oracle.com/javase/tutorial/java)

#### Sections

* [Static methods](#methods)
* [UML](#uml)
* [Overloading](#overloading)
* [Misc](#misc)
* [Classes](#classes)
* [OO Designs](#oo-designs)
  * [Composition](#composition)
  * [Inheritance](#inheritance)
  * [Polymorphism](#polymorphism)

## Encapsulation

### Members

* **`public`**

The class/variable/method is accessible and available to all the other objects in the system.

* **`private`**

The class/variable/method is accessible and available within **this class only**.

* **`static`**

They belong to the **class** instead of a specific instance.

It means that only **one** instance of a `static` field exists and it will be **shared by all instances** - like a global variable.


|Modifier      |Class|Package|Subclass|World|
|--------------|-----|-------|--------|-----|
|`public`      |Y    |Y      |Y       |Y    |
|`protected`   |Y    |Y      |Y       |N    |
|`no modifier` |Y    |Y      |N       |N    |
|`private`     |Y    |N      |N       |N    |

**`final static`**

* Useful for constants that are shared for all classes.

### Methods

**`static`**

Is a bit more interesting. 
* A `static` method belongs to the class rather than object of a class.
* A `static` method can be invoked without the need for creating an instance of a class.
* A `static` method can access static data member and **can change** the value of it.

#### Restrictions

* **Instance methods** can access **instance** variables and **instance** methods directly.
* **Instance methods** can access **class** variables and **class** methods directly.
* **Class methods** can access **class** variables and **class** methods directly.
* **Class methods** **cannot** access **instance variables or instance methods** directly—they must use an object reference. 
  * Also, class methods **cannot** use the `this` keyword as there is **no** instance for `this` to refer to.

You can also have a **static block**:

* Is used to initialize the `static` data member - but not instance variables!.
* It is executed before main method at the time of classloading.

```java
class Example {
    public static String staticString;

    static {
        staticString = "Static block example - intialised before main!";
    }
}       
```

#### Initialiser blocks

* Similarly to `static` blocks, you can have initialiser blocks for **instance** variables.

```java
public Something {
     private String privateInstanceString;
     
     {
         this.privateInstanceString = "Hello world!";
     }
}
```

## UML

```
+: public
-: private

Object:
+------------------+
| ClassName        |
+------------------+
| +rad:double=1.0  |
| -area:float=0.0  |
+------------------+
| +getArea():float |
+------------------+

Instance:
+------------------+
| c1               |
+------------------+
| +rad:double=3.3  |
| -area:float=0.0  |
+------------------+
| +getArea():float |
+------------------+

```

## Overloading

* If two methods have the same name but different arguments, they can be **overridden**.
* You can also do this with `constructors`.
* It is used so for different number of args and types, you don't have to add a new method - use sparingly as it decreases readability.

```java
public class TestMethodOverloading {

   public static int average(int n1, int n2) {          // version A
      System.out.println("Run version A");
      return (n1+n2)/2;
   }
   public static double average(double n1, double n2) { // version B
      System.out.println("Run version B");
      return (n1+n2)/2;
   }

   public static void main(String[] args) {
      System.out.println(average(1, 2));     // vA
      System.out.println(average(1.0, 2.0)); // vB

      // vB - int(2) implicitly casted to double(2.0)
      System.out.println(average(1.0, 2));   

      // Compilation Error - No matching method
      // average(1, 2, 3, 4);                
   }
}
```

## Misc

**`this`**

* `this.varName` refers to `varName` of this instance; `this.methodName()` invokes `methodName()` of this instance.
* In a **constructor**, we can use `this()` to call **another** constructor of this class.
* Inside a **method**, we can use the statement "return this" to return **this** instance to the caller.

**`final`**

* A `final` **primitive** variable cannot be re-assigned a new value.
* A `final` **instance** cannot be re-assigned a new object.
* A `final` **class** cannot be sub-classed (or extended).
* A `final` **method** cannot be overridden.

**`isinstanceof`**

* Returns `true` if an object is an instance of a particular class.
* See also [Down-casting](#down-casting).

### Reference passing

[Java docs about passing by value](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html)

* For **primitive** types, Java passes by **value** - so once the method returns, the argument that was passed doesn't retain the modified value.
* For **reference** types, Java also passes by **value** - this means the value the object references **can change** but **not where it's pointing to!**
  * i.e. you can't change where the reference (or pointer) points to e.g. `ref = new Object();`

## Classes

There's a lot to cover but some funky things:
* Nested and local classes
* Anonymous classes


#### Anonymous class

* An anonymous class has access to the members of its **enclosing** class.
* An anonymous class cannot access local variables in its enclosing scope that are **not** declared as `final` or effectively final.
* Like a nested class, a declaration of a type (such as a variable) in an anonymous class **shadows** any other declarations in the enclosing scope that have the same name.
* Anonymous classes also have the same restrictions as local classes with respect to their members:
* You **cannot** declare `static` initializers or member interfaces in an anonymous class.
* An anonymous **class** can have `static` members provided that they are **constant** variables.

Note that you can declare the following in anonymous classes:
* Fields
* Extra methods (even if they do not implement any methods of the supertype)
* Instance initializers
* Local classes


```java
public class Hello {
    
    public static void main(String[] args) {

        World helloWorld = new World() {
            // You can define local members here but no constructors!
            public void printStuff() {
                System.out.println("Hello world!");
            }
        }
    }

}
```


## OO Designs

* [Composition](#composition)
* [Inheritance](#inheritance)
* [Polymorphism](#polymorphism)
* [Abstract](#abstract)

### Composition

Pretty standard, you're using existing objects inside the `Class`.
With composition (aka aggregation), you define a new class, which is composed of existing classes.

```java
public class Book {

   private String name;
   private Author author; // Contains only one Author
   ...
```

**UML:**

```
+-------+       +-------+
| Book  |<>----1| Author|
+-------+       +-------+
```

### Inheritance

* In OOP, we often organize classes in hierarchy to avoid duplication and reduce redundancy. 
* The classes in the **lower hierarchy inherit** all the variables (`static` attributes) and methods (dynamic behaviors) from the higher hierarchies. 
* A class in the lower hierarchy is called a subclass (or **derived**, child, extended class). A class in the upper hierarchy is called a superclass (or base, parent class). 
* By pulling out all the **common** variables and methods into the superclasses, and leave the **specialized** variables and methods in the subclasses, redundancy can be greatly reduced or eliminated as these common variables and methods do not need to be repeated in all the subclasses. For example:

```
                          +--------------+
                          | SoccerPlayer |
                          +-------.------+
                                 /_\
                                  |
           +----------------------+--------------------+
           |                                           |
  +----------------+                         +------------------+
  | Forward        |                         | Reserve          |
  +----------------+                         +------------------+
```

```java
class Goalkeeper extends SoccerPlayer {......}
...

public class Cylinder extends Circle {

   private double height;    // private instance
   
   // Constructors - overloading!
   public Cylinder() {
      super();               // invoke superclass' constructor Circle()
      this.height = 1.0;
   }

   public Cylinder(double height) {
      super();               // invoke superclass' constructor Circle()
      this.height = height;
   }

   public Cylinder(double height, double radius) {
      super(radius);         // invoke superclass' constructor Circle(radius)
      this.height = height;
   }

   // invoke superclass' constructor Circle(radius, color)
   public Cylinder(double height, double radius, String color) {
      super(radius, color);  // invoke superclass' constructor Circle(radius, color)
      this.height = height;
   }
   ...
```

#### Method overriding and hiding

* Using the `@Override` annotation, this is actually optional. But it is explicit and prevents mistypes.

```java
public class Cylinder extends Circle {
...

   // Override the getArea() method inherited from superclass Circle
   @Override
   public double getArea() {
      return 2*Math.PI*getRadius()*height + 2*super.getArea();
   }

   // And so on, for a cylinder, you should override volume, etc.
   // Remember about private members - hence the use of public methods
}
```

#### super

* `super` refers to the superclass, which could be the immediate **parent** or its **ancestor**.
* It allows the subclass to access superclass' methods and variables within the subclass' definition. 

For example:

* `super()` and `super(argumentList)` can be used invoke the superclass’ constructor. 
* If the subclass overrides a method inherited from its superclass, says `getArea()`, you can use `super.getArea()` to invoke the **superclass' version** within the subclass definition. 
* Similarly, if your subclass **hides** one of the superclass' variable, you can use `super.varName` to refer to the hidden variable within the subclass definition.

#### Constructors

  Recall that the subclass inherits **all** the variables and methods from its superclasses. Nonetheless, the subclass **does not inherit the constructors** of its superclasses. Each class in Java defines its own constructors.

  In the body of a constructor, you can use `super(args)` to invoke a constructor of its immediate superclass. Note that super(args), if it is used, must be the **first statement in the subclass' constructor**. 
  
  If it is **not** used in the constructor, Java compiler automatically insert a `super()` statement to invoke the no-arg constructor of its immediate superclass. This follows the fact that the *parent must be born before the child* can be born. You need to properly construct the superclasses before you can construct the subclass.


#### Default no-arg constructors

If **no** constructor is defined in a class, Java compiler automatically create a no-argument (no-arg) constructor, that simply issues a `super()` call, as follows:

```java
// If no constructor is defined in a class, compiler inserts this no-arg constructor 
public ClassName() 
{  
   super();   // call the superclass' no-arg constructor
}
```

  The default no-arg constructor will **not** be automatically generated, if **one (or more) constructor was defined**. In other words, you need to define no-arg constructor explicitly if other constructors were defined.

  If the immediate superclass does not have the default constructor (it defines some constructors but does not define a no-arg constructor), you will get a compilation error in doing a super() call. Note that Java compiler inserts a super() as the first statement in a constructor if there is no super(args).


### Polymorphism

#### Substitution

  A subclass possesses all the attributes and operations of its superclass (because a subclass inherited all attributes and operations from its superclass). 

  This means that a subclass object can do whatever its superclass can do. As a result, we can substitute a subclass instance when a superclass instance is expected, and everything shall work fine. This is called substitutability.

An example:

```java
// Substitute a subclass instance to a superclass reference
// Compiler checks to ensure that R-value is a subclass of L-value. 
// Known as up-casting (Circle = superclass)
Circle c1 = new Cylinder(1.1, 2.2);

// You can invoke all the methods defined in the Circle class for the reference c1
// Invoke superclass Circle's methods
c1.getRadius();

// CANNOT invoke method in Cylinder as it is a Circle reference!
c1.getVolume();  // compilation error
```

**Notes**:

* The error is because `c1` is a **reference** to the Circle class, which does **not** know about methods defined in the subclass Cylinder.
* `c1` is a reference to the Circle class, but holds an **object of its subclass Cylinder**. 
* `c1` retains its internal identity. In our example, the subclass Cylinder overrides methods `getArea()` and `toString()`. 
* `c1.getArea()` or `c1.toString()` invokes the **overridden** version defined in the subclass Cylinder, instead of the version defined in Circle. **This is because c1 is in fact holding a Cylinder object internally.**

```java
// But c1 runs the Cylinder overriden methods
c1.toString();  // Run the overridden version!
c1.getArea();   // Run the overridden version!
```

#### Summary

* A subclass instance can be assigned (substituted) to a superclass' reference.
* Once substituted, we can invoke methods defined in the superclass; we **cannot** invoke methods defined in the subclass.
* However, if the **subclass overrides** inherited methods from the superclass, the subclass **(overridden) versions** will be invoked.

#### Up-casting

* Substituting a subclass instance for its superclass is called "upcasting". 
* This is because, in a UML class diagram, subclass is often drawn below its superclass. 
* Upcasting is always safe because a subclass instance possesses all the properties of its superclass and can do whatever its superclass can do. 
* The compiler checks for valid upcasting and issues error "incompatible types" otherwise. If RHS is a subclass of LHS.

#### Down-casting

* You can revert a substituted instance back to a subclass reference. This is called "downcasting". 

For example:

```java
Circle c1 = new Cylinder(1.1, 2.2);  // upcast is safe
Cylinder cy1 = (Cylinder) c1;        // downcast needs the casting operator

// The above is usually checked at compile time - if at runtime:
Circle c1 = new Circle(5);
Point p1 = new Point();
 
// compilation error: incompatible types (Point is not a subclass of Circle)
c1 = p1;

// runtime error: java.lang.ClassCastException: Point cannot be casted to Circle
c1 = (Circle)p1;
```

* Downcasting requires explicit type casting operator in the form of prefix operator (new-type). 
* Downcasting is not always safe, and throws a runtime `ClassCastException` if the instance to be downcasted **does not** belong to the correct subclass. 
* A subclass object can be substituted for its superclass, but the **reverse is not true**.
* Pretty confusing - easy to get wrong.


```java
anObject instanceof aClass
...

// An instance of subclass is also an instance of its superclass. For example:

Circle c1 = new Circle(1.1);
Cylinder cy1 = new Cylinder(2.2, 3.3);

System.out.println(c1 instanceof Circle);    // true
System.out.println(c1 instanceof Cylinder);  // false
System.out.println(cy1 instanceof Cylinder); // true
System.out.println(cy1 instanceof Circle);   // true
 
Circle c2 = new Cylinder(4.4, 5.5);
System.out.println(c2 instanceof Circle);    // true
System.out.println(c2 instanceof Cylinder);  // true
```

#### Polymorphism summary

* A subclass instance processes all the attributes operations of its superclass. When a superclass instance is expected, it can be substituted by a subclass instance. In other words, a reference to a class may hold an instance of that class or an instance of one of its subclasses - it is called **substitutability**.
* If a subclass instance is assign to a superclass reference, you can invoke the methods defined in the superclass only. You **cannot** invoke methods defined in the subclass.
* However, the substituted instance retains its own identity in terms of overridden methods and hiding variables. If the subclass overrides methods in the superclass, the subclass's version will be executed, **instead** of the superclass's version.


### Abstract classes & Interfaces

**`abstract`**



