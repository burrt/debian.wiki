
# Encapsulation

### Members

**`public`**

  The class/variable/method is accessible and available to all the other objects in the system.

**`private`**

  The class/variable/method is accessible and available within this class only.

  Member variables of a class are typically hidden from the outside word (i.e., the other classes), with `private` access control modifier. Access to the member variables are provided via `public` assessor methods, eg. `getRadius()

**`static`**

`static` members belong to the **class** instead of a specific instance.

It means that only **one** instance of a static field exists even if you create a million instances of the class or you don't create any. It will be **shared by all instances.**

Since `static` methods also do **not** belong to a specific instance, they can't refer to instance members (how would you know which instance Hello class you want to refer to?). static members can only refer to static members. Instance members can, of course access static members.

### Method

* `public` and `private` methods are straight forward.

**static**

Is a bit more interesting. 
* A `static` method belongs to the class rather than object of a class.
* A `static` method can be invoked without the need for creating an instance of a class.
* A `static` method can access static data member and **can change** the value of it.

An example:

```java
public static void main(String args[]){  
    Student9.change();  
  
    Student9 s1 = new Student9 (111,"Karan");  
    Student9 s2 = new Student9 (222,"Aryan");  
  
    s1.display();  
    s2.display();  
}  
//Output:111 Karan BBDIT
//       222 Aryan BBDIT
```


# UML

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

# Overloading

* If two methods have the same name but different arguments, they can be 'overridden'
* You can also do this with `constructors`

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
      System.out.println(average(1, 2));     // Use A
      System.out.println(average(1.0, 2.0)); // Use B
      System.out.println(average(1.0, 2));   // Use B - int 2 implicitly casted to double 2.0
      // average(1, 2, 3, 4);                // Compilation Error - No matching method
   }
}
```

# Other Types

### this

* `this.varName` refers to `varName` of this instance; `this.methodName()` invokes `methodName()` of this instance.
* In a **constructor**, we can use `this()` to call **another** constructor of this class.
* Inside a **method**, we can use the statement "return this" to return this instance to the caller.

### final

* A final primitive variable cannot be re-assigned a new value.
* A final instance cannot be re-assigned a new object.
* A final class cannot be sub-classed (or extended).
* A final method cannot be overridden.

# OO Designs

* Composition
* Inheritance
* Polymorphism
* Abstract

## Composition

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

## Inheritance

* In OOP, we often organize classes in hierarchy to avoid duplication and reduce redundancy. 
* The classes in the **lower hierarchy inherit** all the variables (`static` attributes) and methods (dynamic behaviors) from the higher hierarchies. 
* A class in the lower hierarchy is called a subclass (or **derived**, child, extended class). A class in the upper hierarchy is called a superclass (or base, parent class). 
* By pulling out all the **common** variables and methods into the superclasses, and leave the **specialized** variables and methods in the subclasses, redundancy can be greatly reduced or eliminated as these common variables and methods do not need to be repeated in all the subclasses. For example:

```
                          +--------------+
                          | SoccerPlayer |
                          +--------------+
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
   
   // Constructors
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
