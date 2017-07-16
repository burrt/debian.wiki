# Links:

- https://developers.google.com/edu/python/
- https://docs.python.org/2/

## Something about Main

```python
  print __name__
  if __name__ == '__main__':
    print 'XXXX'
```
A file foo.py can be used in two ways.

1. imported in another file : `import foo`

In this case `__name__` is `foo`, the code section does **not** get executed and does **not** `print XXXX`.

2. executed directly : `python foo.py`

When it is executed directly, `__name__` is same as `__main__` and the code in that section is executed and prints XXXX

One of the use of this functionality to write various kind of unit tests within the same module. 

### Strings

```
  >>> word = 'Python'
  >>> word[5]                              # character in position 5
  'n'
  >>> word[-2]                             # second-last character- indices may also be negative numbers
  'o'                                      # to start counting from the right:
  >>> word[2:5]                            # characters from position 2 (included) to 5 (excluded)
  'tho'
  >>> word[0] = 'J'                        # ERROR: python strings are immutable!
  >>> 'J' + word[1:]                       # need to append or create a new variable for 'J'
  'Jython'
```
- some functions on strings:
  - len()
  - `u'somestring'`                        # convert to unicode? ur'string' with raw mode


## Lists: mutable!

- can be sliced + indexed + concatenated
```python
  >> squares = [1, 4, 9, 16, 25]
  >>> squares
  [1, 4, 9, 16, 25]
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
  >>> a = ['a', 'b', 'c']                        # can make nested lists
  >>> n = [1, 2, 3]
  >>> x = [a, n]
  >>> x
  [['a', 'b', 'c'], [1, 2, 3]]                   # 2-D list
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

