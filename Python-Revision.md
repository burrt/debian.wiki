**To be updated for Python 3!!**

# Links:

* https://developers.google.com/edu/python/
* https://docs.python.org/2/
* https://stackoverflow.com/questions/231767/what-does-the-yield-keyword-do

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

A file foo.py can be used in two ways:

1. Imported in another file : `import foo`
    * In this case `__name__` is `foo`, the code section does **not** get executed and does **not** `print 'match`.
2. Executed directly : `python foo.py`
    * When it is executed directly, `__name__` is same as `__main__` and therefore `print 'match'`.

#### Misc.

```python
# a if condition else b
x = 100 if True else 0

```

### LEGB-rule

**Local -> Enclosed -> Global -> Built-in**

where the arrows should denote the direction of the namespace-hierarchy search order.

1. **Local** can be inside a function or class method, for example.
2. **Enclosed** can be its enclosing function, e.g., if a function is wrapped inside another function.
3. **Global** refers to the uppermost level of the executing script itself

### Threading

There are a few ways to do threading that I've tried:
1. Use `import threading`
2. Use `from multiprocessing.pool import ThreadPool`

Yielding threads:
* `time.sleep(0)` is sufficient to yield control
  * It doesn't need to be a positive number. 

```python
def foo():
  print "foo"

if __name__ == '__main__':
  import threading

  # We can create a thread list
  threadList = []

  # You can pass arguments as well with args=(a1, a2)
  # Daemon is interesting, useful for keeping TCP connections alive for example
  t = threading.Thread(target=foo)
  t.daemon = True
  t.start()

  # We can then poll if all threads are done
  for thread in threadList:
    if thread.isAlive() == False:
      threadList.remove(thread)

  # Alternatively - wait until thread has finished
  t.join()
```

Using `ThreadPool`:

* You can use the `map` function to give each thread an object to process e.g. list object
  * This is a way to add additional function parameters with `from functools import partial`
* You can also use a `Queue` which is thread-safe and implements all locking semantics.

```python
def foo(input):
  print input

if __name__ == '__main__':
  from multiprocessing.pool import ThreadPool

  # We can set the number of worker threads - defaults to number of cores
  # It also automatically adds jobs for idle workers
  pool = ThreadPool(4)

  # Example to thread a function with multiple arguments
  # manyArgFunc = partial(someFunction, func_param1)
  # pool.map(manyArgFunc, func_param2)

  # Map function automatically stores the output of foo() into an array 
  input = ['1', '2', '3']
  results = []
  try:
    results = pool.map(foo, input)
  except Exception as e:
    print e

  # Close the pool - can't add any more jobs
  # Wait for the jobs to complete before exiting
  pool.close()
  pool.join()
```

### For loops

* `range(0, 10)` returns an iterator, list, and will be stored in memory. Use this to generate lists.
* `xrange(0, 10)` returns a sequence object and lazy generates values - doesn't store whole 10 integers in memory. Use this for loops.
* Use of other built-ins like `reversed()`, `sorted()`, `list.sort()`.

```python
num_list1 = range(10, 20)
num_list2 = range(20, 30)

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

### Dictionaries etc.

* `dict.items()`
* `dict.keys()`
* `dict.values()` 

Return a **copy** of the dictionary's list of `(k, v)` pair, keys and values.

* `dict.iteritems()` 
* `dict.iterkeys()`
* `dict.itervalues()` 

Return an **iterator** over the dictionary’s `(k, v)` pair, keys and values.

* `dict.viewitems()`
* `dict.viewkeys()`
* `dict.viewvalues()` 

Return the view objects, which can reflect the dictionary's changes. (i.e. if you `del` an item or add a `(k,v)` pair in the dictionary, the view object can automatically change at the same time.)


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

```python
  >>> word = 'Python'
  >>> word[-2]          # second-last character- indices may also be negative numbers
  'o'                   # to start counting from the right:

  >>> word[2:5]         # characters from position 2 (included) to 5 (excluded)
  'tho'

  >>> word[0] = 'J'     # ERROR: python strings are immutable!
  >>> 'J' + word[1:]    # need to append or create a new variable for 'J'
  'Jython'
```
* Some functions on strings:
  * `len()`
  * `u'somestring'        # convert to unicode? ur'string' with raw mode`


## Lists: mutable!

* Can be sliced, indexed and concatenated.

```python
  >> squares = [1, 4, 9, 16, 25]
  >>> squares + [36, 49, 64, 81, 100]
  [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

  >>> squares[0] = 0                             # can change index of list
  [0, 4, 9, 16, 25, 36, 49, 64, 81, 100]

  >>> cubes.append(7 ** 3)                       # and the cube of 7
  >>> cubes
  [1, 8, 27, 64, 125, 343]
```
- can be sliced and cleared entirely
```python
  >>> letters[2:5] = ['C', 'D', 'E']
  >>> letters[:] = []
  >>> letters
  []

  >>> a = ['a', 'b', 'c']                  # can make nested lists
  >>> n = [1, 2, 3]
  >>> x = [a, n]
  >>> x
  [['a', 'b', 'c'], [1, 2, 3]]             # 2-D list

  >>> x[0]
  ['a', 'b', 'c']

  >>> x[0][1]
  'b'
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
|**        |Exponentiation (raise to the power)                                             |
|~ + -     |Complement, unary plus and minus (method names for the last two are +@ and -@)  |
|* / % //  |Multiply, divide, modulo and floor division                                     |
|+ -       |Addition and subtraction                                                        |
|>> <<     |Right and left bitwise shift                                                    |
|&         |Bitwise 'AND'td>                                                                |
|^ |       |Bitwise exclusive `OR' and regular `OR'                                         |
|<= < > >= |Comparison operators                                                            |
|<> == !=  |Equality operators                                                              |
|= %= /= <br>//= -= += *= **= |Assignment operators                                         |
|is is not  |Identity operators                                                             |
|in not in  |Membership operators                                                           |
|not or and |Logical operators                                                              |
