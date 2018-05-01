
## Links

[MS C# Guide](https://docs.microsoft.com/en-us/dotnet/csharp/index)

## Basics

* [Types](#types)
* [Expressions](#expressions)
* [Delegates](#delegates)
* [Exceptions](#exceptions)
* [Misc examples](#misc-examples)
* [Classes](#classes)
    * [Accessibility](#accessibility)
    * [Abstract](#abstract)


### Types

* Value types
* Reference types

#### Value types

* Simple:
    * `sbyte`, `short`, `int`, `long`
    * `byte`, `ushort`, `uint`, `ulong`
    * `char` - UTF-16
    * `float`, `double`
    * `decimal` - high precision
    * `bool`
* Enum types
    * User-defined types of the form `enum E {...}`
* Struct types
    * User-defined types of the form `struct S {...}`
* Nullable value types
    Extensions of all other value types with a `null` value

#### Reference types

* Class types
    * Ultimate base class of all other types: `object`
    * Unicode strings: `string` - UTF-16
    * User-defined types of the form `class C {...}`
* Interface types
    * User-defined types of the form `interface I {...}`
* Array types
    * Single- and multi-dimensional, for example, `int[]` and `int[,]`
* Delegate types
    * User-defined types of the form delegate `int D(...)`

### Expressions

[More here](https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/expressions).

Some interesting ones:
* `new T(...)`: Object and delegate creation
* `new T(...){...}`: Object creation with initializer
* `new {...}`: Anonymous object initializer
* `new T[...]`: Array creation
* `typeof(T)`: Obtain Type object for T
* `checked(x)`: Evaluate expression in checked context
* `unchecked(x)`: Evaluate expression in unchecked context
* `default(T)`: Obtain default value of type T
* `delegate {...}`: Anonymous function (anonymous method)
* `x is T`: Return `true` if `x` is a `T`, `false` otherwise
* `x as T`: Return `x` typed as `T`, or `null` if `x` is not a `T`
* `x ?? y`: Evaluates to `y` if `x` is `null`, to `x` otherwise
* `x ? y : z`: Evaluates `y` if `x` is `true`, `z` if `x` is `false`
* `(T x) => y`: Anonymous function (lambda expression)

### Delegates

* These are basically function pointer equivalent

```c#
// declare this is in some namespace
public delegate int DelegateName(int firstArg, int secondArg);

// now you can instantiate the delegate function in some constructor for example
public class bar
{
    DelegateName FunctionPtr;
    public bar()
    {
        FunctionPtr = new DelegateName(foo);
        // alternatively you can do this?
        // FunctionPtr = foo;
        // we can call/(de)attach multiple delegates - can no longer reset FunctionPtr
        // FunctionPtr += foo2
        // FunctionPtr -= foo2
    }

    // here's a function
    public int foo(int x, y)
    {
        return x + y;
    }

    // now we can run the delegate in a property for example
    private int _sum = 0;
    public int PropertyNameSum
    { 
        get
        {
            return _sum;
        }
        set
        {
            _sum = FunctionPtr(0, value);
        }
    }
}
```

### Exceptions

```c#
try
{
    int x = 10 / 0;
}
catch (DivideByZero ex)
{
    Console.WriteLine("Trying to divide by zero");
}
```


### Misc examples

```c#
// foreach
static void ForEachStatement(string[] args)
{
    foreach (string s in args) 
    {
        Console.WriteLine(s);
    }
}

// goto
static void GoToStatement(string[] args)
{
    int i = 0;
    goto check;
    loop:
    Console.WriteLine(args[i++]);
    check:
    if (i < args.Length) 
        goto loop;
}

// yield
static IEnumerable<int> Range(int from, int to) 
{
    for (int i = from; i < to; i++) 
    {
        yield return i;
    }
    yield break;
}
static void YieldStatement(string[] args)
{
    foreach (int i in Range(-10,10)) 
    {
        Console.WriteLine(i);
    }
}

// try, catch, throw
static double Divide(double x, double y) 
{
    if (y == 0) 
        throw new DivideByZeroException();
    return x / y;
}
static void TryCatch(string[] args) 
{
    try 
    {
        if (args.Length != 2) 
        {
            throw new InvalidOperationException("Two numbers required");
        }
        double x = double.Parse(args[0]);
        double y = double.Parse(args[1]);
        Console.WriteLine(Divide(x, y));
    }
    catch (InvalidOperationException e) 
    {
        Console.WriteLine(e.Message);
    }
    finally 
    {
        Console.WriteLine("Good bye!");
    }
}

// checked
static void CheckedUnchecked(string[] args) 
{
    int x = int.MaxValue;
    unchecked 
    {
        Console.WriteLine(x + 1);  // Overflow
    }
    checked 
    {
        Console.WriteLine(x + 1);  // Exception
    }     
}

//lock
class Account
{
    decimal balance;
    private readonly object sync = new object();
    public void Withdraw(decimal amount) 
    {
        lock (sync) 
        {
            if (amount > balance) 
            {
                throw new Exception(
                    "Insufficient funds");
            }
            balance -= amount;
        }
    }
}

// using - auto garbage collection like with in Python
static void UsingStatement(string[] args) 
{
    using (TextWriter w = File.CreateText("test.txt")) 
    {
        w.WriteLine("Line one");
        w.WriteLine("Line two");
    }
}
```

### Classes

**Members** of a class can be `static` or `instance` members. These include:

* Constants
    * Constant values associated with the class
* Fields
    * Variables of the class
* Methods
    * Computations and actions that can be performed by the class
* Properties
    * Actions associated with reading and writing named properties of the class
    * `set {...}`, `get {...}`
* Indexers
    * Actions associated with indexing instances of the class like an array
* Events
    * Notifications that can be generated by the class
    * `EventHandler`
* Operators
    * Conversions and expression operators supported by the class
* Constructors
    * Actions required to initialize instances of the class or the class itself
* Finalizers
    * Actions to perform before instances of the class are permanently discarded
    * Not recommended since C# has an automatic garbage collection
* Types
    * Nested types declared by the class

#### Accessibility

* `public`
    * Access not limited
* `protected`
    * Access limited to this class or classes derived from this class
* `internal`
    * Access limited to the current assembly (.exe, .dll, etc.)
* `protected internal`
    * Access limited to the containing class or classes derived from the containing class
* `private`
    * Access limited to this class
* `private protected`
    * Access limited to the containing class or classes derived from the containing type within the same assembly

#### Base classes

```c#

public class Point
{
    public int x, y;
    public Point(int x, int y) 
    {
        this.x = x;
        this.y = y;
    }
}
public class Point3D: Point
{
    public int z;
    public Point3D(int x, int y, int z) : 
        base(x, y) 
    {
        this.z = z;
    }
}

// up-casting works as intended
Point a = new Point(10, 20);
Point b = new Point3D(10, 20, 30);
```

#### Parameters

Like D, it supports both **value and reference parameters**. Value parameters means that the arguments are initialised as local variables, reference parameters `ref` are not!

##### Reference parameter

```c#
using System;
class RefExample
{
    static void Swap(ref int x, ref int y) 
    {
        int temp = x;
        x = y;
        y = temp;
    }
    public static void SwapExample() 
    {
        int i = 1, j = 2;
        Swap(ref i, ref j);
        Console.WriteLine($"{i} {j}");    // Outputs "2 1"
    }
}
```

##### Out parameter

```c#
using System;
    class OutExample
    {
        static void Divide(int x, int y, out int result, out int remainder) 
        {
            result = x / y;
            remainder = x % y;
        }
        public static void OutUsage() 
        {
            Divide(10, 3, out int res, out int rem);
            Console.WriteLine("{0} {1}", res, rem);	// Outputs "3 1"
        }
    }
}
```

##### Parameter array

```c#
public class Console
{
    public static void Write(string fmt, params object[] args) { }
    public static void WriteLine(string fmt, params object[] args) { }
    // ...
}

Console.WriteLine("x={0} y={1} z={2}", x, y, z);
// equivalent
string s = "x={0} y={1} z={2}";
object[] args = new object[3];
args[0] = x;
args[1] = y;
args[2] = z;
Console.WriteLine(s, args);
```

#### Methods

Remember that `static` methods **cannot** access instance methods while instance methods can access both since `static` methods belong to the class.

* Virtual
    * `virtual` modifier
    * *run-time* type of instance is determines the actual method implementation
    * these methods **can** be modified in a derived class
    * you **cannot** use these modifiers with virtual methods: `static`, `abstract, `override`
* Non-virtual
    * default method types
    * *compile-time* type of instance is determines the actual method implementation
* Abstract
    * they are `virtual` methods with **no** implementation and can only belong in an `abstract` class
    * they **must** be overridden in a non-abstract derived class

A basic use case:

```c#
using System;
using System.Collections.Generic;
public abstract class Expression
{
    public abstract double Evaluate(Dictionary<string,object> vars);
}

public class Constant: Expression
{
    double value;
    public Constant(double value) 
    {
        this.value = value;
    }
    // overriding abstract methods in a derived class is mandatory
    public override double Evaluate(Dictionary<string,object> vars) 
    {
        return value;
    }
}
```

Example of virtual and non-virtual:

```c#
public class Base
{
    public virtual void Foo()
    {
        Console.WriteLine("base");
    }
}

public class Derived
{
    public virtual void Foo()
    {
        Console.WriteLine("derived");
    }
}
```

#### Abstract

* Can contain partial implementations of a class - thus **cannot** be instantiated
* Often paired with `override` and `virtual`
* Remember; an `abstract` method has **no** implementation but an `abstract` class can have virtual or non-virtual methods
* If a class derives from an `abstract` class, check permissions e.g. `private` -> `protected`

#### Interface

* Can **only** contain `abstract` methods
* **All** methods are not implemented
* If you are inheriting a base class and also implementing an interface, inheritance comes first

