
* Basic:
    * `a, X, 9`, < -- ordinary characters just match themselves exactly. The meta-characters which do not match themselves because they have special meanings are: . ^ $ * + ? { [ ] \ | ( ) 
    * `. (a period)` -- matches **any single character except** newline '\n'
    * `\w` -- (lowercase w) matches a "word" character: a letter or digit or underbar [a-zA-Z0-9_]. Note that although "word" is the mnemonic for this, it only matches a single word char, not a whole word. \W (upper case W) matches any non-word character.
    * `\b` -- boundary between word and non-word
    * `\s` -- (lowercase s) matches a single whitespace character -- space, newline, return, tab, form [ \n\r\t\f]. \S (upper case S) matches any non-whitespace character.
    * `\t, \n, \r` -- tab, newline, return
    * `\d` -- decimal digit [0-9] (some older regex utilities do not support but \d, but they all support \w and \s)
    * `^` = start, $ = end -- match the start or end of the string
    * `\` -- inhibit the "specialness" of a character. So, for example, use \. to match a period or \\ to match a slash. If you are unsure if a character has special meaning, such as '@', you can put a slash in front of it, \@, to make sure it is treated just as a character.

* Repetition:
    * `+` -- 1 or more occurrences of the pattern to its left, e.g. 'i+' = one or more i's
    * `*` -- 0 or more occurrences of the pattern to its left
    * `?` -- match 0 or 1 occurrences of the pattern to its left

* Email shit:

```python
  str = 'purple alice-b@google.com monkey dishwasher'
  match = re.search(r'\w+@\w+', str)
  if match:
    print match.group()  ## 'b@google'
```

* Square brackets:

```python
  match = re.search(r'[\w.-]+@[\w.-]+', str)
  if match:
    print match.group()  ## 'alice-b@google.com'
```

* Group extraction:

```python
  str = 'purple alice-b@google.com monkey dishwasher'
  match = re.search('([\w.-]+)@([\w.-]+)', str)
  if match:
    print match.group()   ## 'alice-b@google.com' (the whole match)
    print match.group(1)  ## 'alice-b' (the username, group 1)
    print match.group(2)  ## 'google.com' (the host, group 2)
```

* Find all:

```python
  ## Suppose we have a text with many email addresses
  str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'

  ## Here re.findall() returns a list of all the found email strings
  emails = re.findall(r'[\w\.-]+@[\w\.-]+', str) ## ['alice@google.com', 'bob@abc.com']
  for email in emails:
    # do something with each found email string
    print email
```
```python
  # Open file
  f = open('test.txt', 'r')
  # Feed the file text into findall(); it returns a list of all the found strings
  strings = re.findall(r'some pattern', f.read())
```
```python
 str = 'purple alice@google.com, blah monkey bob@abc.com blah dishwasher'
  tuples = re.findall(r'([\w\.-]+)@([\w\.-]+)', str)
  print tuples  ## [('alice', 'google.com'), ('bob', 'abc.com')]
  for tuple in tuples:
    print tuple[0]  ## username
    print tuple[1]  ## host
```

* Options

    * `IGNORECASE` -- ignore upper/lowercase differences for matching, so 'a' matches both 'a' and 'A'.
    * `DOTALL` -- allow dot (.) to match newline -- normally it matches anything **but** newline. This can trip you up -- you think .* matches everything, but by default it does not go past the end of a line. Note that `\s` (whitespace) includes newlines, so if you want to **match a run of whitespace that may include a newline**, you can just use `\s*`
    * `MULTILINE` -- Within a string made of many lines, allow ^ and $ to match the start and end of each line. Normally `^/$` would just match the start and end of the whole string.

```python
// For `search()` or `findall()` etc. 
`re.search(pattern, str, re.IGNORECASE)
```




