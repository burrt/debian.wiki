## Operators

| Operator               | Meaning       | Examples - returns true |
|------------------------|---------------|-------------------------|
|Strict equal (===)      |Returns true if the operands are equal and of the same type. <br> See also Object.is and sameness in JS.	                         | 3 === var1 |
|Strict not equal (!==)	 |Returns true if the operands are of the same type but not equal, or are of different type. | var1 !== "3" | 3 !== '3'|
## Functions

```js
// The following variables are defined in the global scope
var num1 = 20,
    num2 = 3,
    name = 'Chamahk';

// Assign it to a var
var square = function(number) {
    return number * number; 
};
var x = square(4); // x gets the value 16

// Recursive function calls
function factorial(n) {
  if ((n === 0) || (n === 1))
    return 1;
  else
    return (n * factorial(n - 1));
}
```

### Nested functions & closures

* The inner function can be accessed **only** from statements in the **outer** function.
* The inner function forms a **closure**: 
  - the inner function can use the arguments and variables of the outer function
  - while the outer function **cannot** use the arguments and variables of the inner function.

```js
function addSquares(a, b) {
  function square(x) {
    return x * x;
  }
  return square(a) + square(b);
}
a = addSquares(2, 3); // returns 13
c = addSquares(4, 5); // returns 41

// Since the inner function forms a closure, you can call the outer function  
// and specify arguments for both the outer and inner function:

function outside(x) {
  function inside(y) {
    return x + y;
  }
  return inside;
}
fn_inside = outside(3);  // Think of it like: give me a function that adds 3 
result = fn_inside(5);   // to whatever you give it and returns 8

result1 = outside(3)(5); // returns 8
``` 

### Default parameters

```js
function multiply(a, b = 1) {
  return a * b;
}

multiply(5); // 5
```

### Destructuring - some hacky shit

```js
var foo = ['one', 'two', 'three'];

// without destructuring
var one   = foo[0];
var two   = foo[1];
var three = foo[2];

// with destructuring
var [one, two, three] = foo;
```

### Spread

```js
var parts = ['shoulder', 'knees'];
var lyrics = ['head', ...parts, 'and', 'toes'];

// Similarly, the spread operator works with function calls:

function f(x, y, z) { }
var args = [0, 1, 2];
f(...args);
```

## Regex

```js
var re = /ab+c/;
// or
var re = new RegExp('ab+c');
```

## Maps

#### When to use Maps

* Use maps **over** objects when keys are unknown until run time, and when all **keys **are the same type and all **values **are the same type.
* Use maps in case if there is a need to store primitive values as keys because **object treats each key as a string whether it's a number value**, `boolean` value or any other primitive value.
* Use objects when there is logic that operates on individual elements.

#### Advantages over Objects

* The keys of an `Object` are `Strings`, where they can be of any value for a `Map`.
* You can get the size of a Map easily while you have to manually keep track of size for an Object.
* The iteration of maps is in insertion order of the elements.
* An `Object` has a prototype, so there are default keys in the map. 
  * this can be bypassed using `map = Object.create(null)`.

Example:

```js
var sayings = new Map();

sayings.set('dog', 'woof');
sayings.set('cat', 'meow');
sayings.set('elephant', 'toot');
sayings.size;                            // 3
sayings.get('fox');                      // undefined
sayings.has('bird');                     // false
sayings.delete('dog');
sayings.has('dog');                      // false

for (var [key, value] of sayings) {
  console.log(key + ' goes ' + value);
}
// "cat goes meow"
// "elephant goes toot"

sayings.clear();
sayings.size;                            // 0
```

## Objects

```js
// four variables are created and assigned in a single go, 
// separated by commas
var myObj = new Object(),
    str = 'myString',
    rand = Math.random(),
    obj = new Object();

myObj.type              = 'Dot syntax';
myObj['date created']   = 'String with space';
myObj[str]              = 'String value';
myObj[rand]             = 'Random Number';
myObj[obj]              = 'Object';  // Since Object keys are strings, obj.toString()
myObj['']               = 'Even an empty string'; 

console.log(myObj);
console.log(Object.keys(myObj));
console.log(Object.getOwnPropertyNames(myObj));
```

#### Other useful things with Objects

```js
// You can conditionally create variables, or for this case, an Object
// myHonda contains a property engine which also has its own properties
if (cond) var myHonda = {color: 'red', 
                         wheels: 4, 
                         engine: {cylinders: 4, size: 2.2, list: [1, 2, 3]}};
```

Also Objects can also contain other objects:

```js
// We can instantiate a function to be used as a Constructor!
function Person(name) {
  this.name = name;
}
var geoff = new Person('Geoff');

function Car(make, model, person) {
  this.make = make;
  this.model = model;
  this.person = person // Person
}
var myFord = new Car('Ford', 1995, geoff);
console.log(myFord);
console.log(myFord.person.name);            // And we can access the Object's properties
geoff.name = 'Namechange';                  // myFord will also get the updated change
```

You can use a default constructor like normal:

```js
// Animal properties and method encapsulation
var Animal = {
  type: 'Invertebrates',     // Default value of properties
  displayType: function() {  // Method which will display type of Animal
    console.log(this.type);
  }
};

// Create new animal type called animal1 
var animal1 = Object.create(Animal);
animal1.displayType(); // Output:Invertebrates

// Create new animal type called Fishes
var fish = Object.create(Animal);
fish.type = 'Fishes';
fish.displayType();    // Output:Fishes
```

#### Briefly on Inheritance

* All objects in JavaScript inherit from **at least one** other object. The object **being inherited** from is known as the `prototype`, and the inherited properties can be found in the prototype object of the constructor. 

Example:
```js
// Animal properties and method encapsulation
var Animal = {
  type: 'Invertebrates',     // Default value of properties
  displayType: function() {  // Method which will display type of Animal
    console.log(this.type);
  }
};

// Create new animal type called animal1 
var animal1 = Object.create(Animal);
animal1.displayType();       // Output: Invertebrates

// Create new animal type called Fishes
var fish = Object.create(Animal);
fish.type = 'Fishes';

// You can also add new methods to existing Objects
fish.newFuncName = existingFunction;
fish.newFunctName();
```

## Arrays & Set

* Normal Arrays behave normally, with duplicates etc.
* `Sets` are basically associative arrays; they can only contain **distinct** values.

Converting Arrays to Sets:
```js
myArr = [1, 1, 2, 2, 3];         // Has duplicates
mySet = [1, 1, 2, 2, 3];         // [1, 2, 3]
myArr = Array.from(mySet);       // Convert to array

mySet2 = new Set([1, 2, 3, 4]);
mySet2 = new Set(myArr);         // Removes duplicates
```


### map()

```js
var numbers = [1, 5, 10, 15];
var roots = numbers.map(function(x) { // roots = [2, 10, 20, 30]
   return x * 2;
});

var numbers = [1, 4, 9];
var roots = numbers.map(Math.sqrt); // roots is now [1, 2, 3]
```

```js
var kvArray = [{key: 1, value: 10}, 
               {key: 2, value: 20}, 
               {key: 3, value: 30}];

var reformattedArray = kvArray.map(function(obj) { 
   var rObj = {};
   rObj[obj.key] = obj.value;
   return rObj;
});

console.log(kvArray);
console.log(kvArray[1].value);              // 20

console.log(reformattedArray);              // [ { '1': 10 }, { '2': 20 }, { '3': 30 } ]
console.log(Object.keys(reformattedArray)); // [ '0', '1', '2' ]
console.log(reformattedArray[2]['3']);      // 30
```


