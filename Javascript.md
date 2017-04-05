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