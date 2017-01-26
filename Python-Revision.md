# Links:

- https://developers.google.com/edu/python/
- https://docs.python.org/2/

# Basics:

## Numbers:

- usual `>>>3*3.1 + 2`
- space `_` uses last printed expression eg.
  ```python
  >>> tax = 12.5 / 100
  >>> price = 100.50
  >>> price * tax
  12.5625
  >>> price + _
  113.0625
  >>> round(_, 2)                              # notice the '_'
  113.06

  ```

## Strings: *not* mutable!

- you can use double quotes "" instead of single if you have "isn't"
- some example:
```python
   >>> s = 'First line.\nSecond line.'          # \n means newline
   >>> s                                        # without print, \n is included in the output
  'First line.\nSecond line.'
  >>> print s                                   # with print, \n produces a new line
  First line.
  Second line.
```
- ignore auto "\n" conversion:
```python
  >>> print r'C:\some\name'                    # note the r before the quote
  C:\some\name
```
- multiple prints:
```python
  >>> 3 * 'un' + 'ium'                         # 3 times 'un', followed by 'ium'
  'unununium'
```
- concat variables and strings
```python
  >>> prefix + 'thon'
  'Python'
```
- indexing strings:
```python
  >>> word = 'Python'
  >>> word[5]                                   # character in position 5
  'n'
  >>> word[-2]                                  # second-last character- indices may also be negative numbers
  'o'                                           # to start counting from the right:
  >>> word[2:5]                                 # characters from position 2 (included) to 5 (excluded)
  'tho'
  >>> word[0] = 'J'                             # ERROR: python strings are immutable!
  >>> 'J' + word[1:]                            # need to append or create a new variable for 'J'
  'Jython'
```
- some functions on strings:
  - len()
  - `u'somestring'`                             # convert to unicode? ur'string' with raw mode
```python
      >>> s = 'supercalifragilisticexpialidocious'
      >>> len(s)
      34
```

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

