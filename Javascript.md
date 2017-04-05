# Javascript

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

// Since the inner function forms a closure, you can call the outer function and specify arguments for 
// both the outer and inner function:

function outside(x) {
  function inside(y) {
    return x + y;
  }
  return inside;
}
fn_inside = outside(3);  // Think of it like: give me a function that adds 3 to whatever you give it
result = fn_inside(5);   // returns 8

result1 = outside(3)(5); // returns 8
``` 

### Default parameters

```js
function multiply(a, b = 1) {
  return a * b;
}

multiply(5); // 5
```


