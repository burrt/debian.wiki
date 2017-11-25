**Python 3 revision in progress!**

# Links:

* https://developers.google.com/edu/python/
* https://docs.python.org/3.6/
* https://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do

# Contents

* [Threading](#threading)

### Quick style guide

```python
# 79 column rule
# module_name, package_name, ClassName, method_name, 
# ExceptionName, function_name, GLOBAL_CONSTANT_NAME, 
# global_var_name, instance_var_name, function_parameter_name, 
# local_var_name
```

### Basics

```python
  print __name__
  if __name__ == '__main__':
    print 'match'
```
One of the use of this functionality to write various kind of unit tests within the same module. For example, you can just import many different modules you have written and call specific functions.

#### Misc.

```python
# a if condition else b
x = 100 if True else 0
```
##### View objects

They provide a dynamic view on the dictionary’s entries, which means that when the dictionary changes, the view reflects these changes.


### LEGB-rule

**Local -> Enclosed -> Global -> Built-in**

where the arrows should denote the direction of the namespace-hierarchy search order.

1. **Local** can be inside a function or class method, for example.
2. **Enclosed** can be its enclosing function, e.g., if a function is wrapped inside another function.
3. **Global** refers to the uppermost level of the executing script itself

### Threading

Python 3.6 now provides some awesome simplification for threading. See [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html).

```python
import concurrent.futures

# We can use a with statement to ensure threads are cleaned up promptly
with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
    execute.map(func, iterable)

    r = executor.submit(func, *args)
    print(r.result()) # also can use as_completed()

```

### For loops

* `range(0, 10)` returns an immutable `range` type - iterator, so you need to cast it as `list(range(10))`.
* Use of other built-ins like `reversed()`, `sorted()`, `list.sort()`.

```python
num_list1 = list(range(10, 20)) # Python 3
num_list2 = list(range(20, 30))

# Get index and value
for i, v in enumerate(num_list1):
    print('index: {0}, value: {1}'.format(i, v))

# Iterate over both lists at the same time
for x, y in zip(num_list1, num_list2):
    print('item1: {0}, item2: {1}'.format(x, y))
```


### Lists, Generators and other interesting built-ins

```python
numberList = [1, 2, 3, 4, 5, 6, 7, 8]

# Basic list comprehension
# someList = [ <output value> for <element> in <list> <optional criteria> ]
squaredList = [x**x for x in numberList if x < 5]

# Using built-in filter()
def lessThanFive(x):
  return x < 5

filteredList = filter(lessThanFive, numberList)
```

### Dictionaries

Thank god PYthon 3.6 reduced the number of functions for iterating over a dictionary!

```python
dict.items()` 
dict.keys()`
dict.values()` 

Return an **view** over the dictionary’s `(k, v)` pair, keys and values.
Remember these are dynamic views of the dictionary itself!

Other:
dict.pop(key)
dict.clear()
```


### filter, map, reduce

```python
# filter(function, sequence)
# applies the function to each element of the sequence
def three_five(x):
    return x % 3 == 0 or x % 5 == 0

filter(three_five, range(100))

# map(function, sequence)
# calls function(element) of the sequence and returns the result as a list
def expd(x):
    return x**x

map(expd, range(10))

# reduce(function, sequence)
# returns a single value constructed by calling the binary function function 
# on the first two items of the sequence, then on the result and the next item, and so on
def sum(seq):
    def add(x, y):
        return x + y
    return reduce(add, seq)
# sum is a built-in, but this is how it's implemented
sum(range(1, 11))

def total(x, y):
     return x + y

reduce(total, range(1, 11))
```

### Time

```python
import datetime

# Getting current time with milliseconds
currTime = datetime.datetime.now()

# Strip the milliseconds from the timestamp
currTime = datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')

# Getting the minutes/seconds etc.
currTime.minute

# Adding minutes/seconds to a timestamp
randSec = randint(0, 9)
randOne = randint(0, 1)
newStamp = ts + datetime.timedelta(minutes=min+randOne, seconds =randSec)

```

### CSV Reader

```python
import csv

def reader():
  with open('eggs.csv', 'rb') as csvfile:
    spamreader = csv.reader(csvfile, delimiter=',', quotechar='|')
    for row in spamreader:
      print ', '.join(row)

# Spam, Spam, Spam, Spam, Spam, Baked Beans
# Spam, Lovely Spam, Wonderful Spam

def writer():
  with open('eggs.csv', 'wb') as csvfile:
    spamwriter = csv.writer(csvfile, delimiter=',',
                            quotechar='|', quoting=csv.QUOTE_MINIMAL)
    spamwriter.writerow(['Spam'] * 5 + ['Baked Beans'])
    spamwriter.writerow(['Spam', 'Lovely Spam', 'Wonderful Spam'])
```


### Strings

* Aren't mutatble

#### Unicode strings

* To be populated..

## Lists

* Mutable, sliced, indexed and concatenated.

```python
l = [0, 1] + [2, 3]
# last element
l = l[:-1] 
```


### Bit manipulation

```python
  >>> "cd".encode("hex")
  '6364'
  >>> hex(10)
  0xa
```

### Operator Precedence

|Operator  | Description                                                                    |
|----------|--------------------------------------------------------------------------------|
|`**`              |Exponentiation (raise to the power)                                             |
|`~` `+` `-`       |Complement, unary plus and minus (method names for the last two are +@ and -@)  |
|`*` `/` `%` `//`  |Multiply, divide, modulo and floor division                                     |
|`+` `-`           |Addition and subtraction                                                        |
|`>>` `<<`         |Right and left bitwise shift                                                    |
|`&`               |Bitwise AND                                                                     |
|`^` `\|`          |Bitwise exclusive 'OR' and regular 'OR'                                         |
|`<=` `<` `>` `>=` |Comparison operators                                                            |
|`<>` `==` `!=`    |Equality operators                                                              |
|`=` `%=` `/=` <br> `//=` `-=` `+=` `*=` `**=` |Assignment operators                                         |
|`is` `is not`     |Identity operators                                                             |
|`in` `not in`     |Membership operators                                                           |
|`not` `or` `and`  |Logical operators                                                              |
