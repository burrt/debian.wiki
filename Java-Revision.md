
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

* If two methods have the same name but different arguments, they can be 'overwridden'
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
      // average(1, 2, 3, 4); // Compilation Error - No matching method
   }
}
```

# this

* `this.varName` refers to `varName` of this instance; `this.methodName()` invokes `methodName()` of this instance.
* In a **constructor**, we can use `this()` to call **another** constructor of this class.
* Inside a **method**, we can use the statement "return this" to return this instance to the caller.

# final

* A final primitive variable cannot be re-assigned a new value.
* A final instance cannot be re-assigned a new object.
* A final class cannot be sub-classed (or extended).
* A final method cannot be overridden.

# Designs

* Composition
* Inheritance
* Polymorphism
* Abstract

## Composition

Pretty standard, you're using existing objects inside the `Class`

```java
public class Book {

   private String name;
   private Author author; // Contains only one Author
   ...
```

UML
```
+-------+       +-------+
| Book  |<>----1| Author|
+-------+       +-------+
```