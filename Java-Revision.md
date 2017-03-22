

# Constructors


```java
  
```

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
+-----------+
| ClassName |
+-----------+
| +members  |
| -member2  |
+-----------+
| +getMem() |
+-----------+

Instance:
+-----------+
| c1        |
+-----------+
| +members  |
| -member2  |
+-----------+
| +getMem() |
+-----------+

```
