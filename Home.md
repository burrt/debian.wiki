#### Exiting VIM - holy ****

`:wq` or `:x`

#### Ternary operator

```c
int x = (true) ? 1 : 2; // boolean_expr ? true : false;  
((i < 3) ? i : j) = 7;  // more fucked up example
```

#### Post and Pre-increment 

```c
int x = 2, y = 3, z = 1;

int result = y++ + z-- + x++;
              3     1      2  = 6
int result2 = y++ + z-- + x++;
               4     0      3  = 7

// Operator++ returns the original value, before incrementing the variable.
// ++operator returns the incremented value
```

#### Generate sha-256

```bash
sha256sum file | diff - shafile
```


#### Export PATH in .bashrc

`export PATH=$PATH:~/opt/bin:~/opt/node/bin`

#### Adding user to another group

`usermod -aG additional_groups username`
* Be sure you don't omit the `-a` flag, otherwise it will also remove the user from groups not in `additional_groups`
* List of groups in `/etc/groups`

#### Making scripts 

* Create your `~/bin` directory
* In your `.bashrc`, add it to your `PATH=$PATH:~/bin`
* Add a shebang `#!/bin/bash` to your script 
* Give it exec permissions: `chmod +x script`

#### Clear the terminal's search history

`history -c` or `reset`

#### Time command: real, user, sys

* **User**: for loops etc. no syscalls
* **System**: time spend in syscalls: read/write/fork etc.
* **Real**: User + System
    * Sometimes not exact; `fork()`, the program might not be "executing" at all

---

### Redirection, `STDOUT`, `STDERR`

`./somescript >/dev/null 2>&1`

To break it up:

* `2` is the handle for standard error or `STDERR`
* `1` is the handle for standard output or `STDOUT`
* `2>&1` is asking to direct all the `STDERR` as `STDOUT`, (i.e. to treat all the error messages generated from the script as its standard output). 
  * Now we already have `>/dev/null` at the end of the script which means **all** `STDOUT` will be written to `/dev/null`. 
  * Since `STDERR` is now going to `STDOUT` (because of `2>&1`) both `STDERR` **and** `STDOUT` go to `/dev/null`.

### File handlers

|Integer value    | Name 	    | `<unistd.h>` symbolic constant | `<stdio.h>` file stream |
| --------------  | ----------------|------------------------------  |-----------------------  |
|0 	          | Standard input  |	STDIN_FILENO                 | stdin                   | 
|1 	          | Standard output |	STDOUT_FILENO                | stdout                  |
|2 	          | Standard error  |	STDERR_FILENO                | stderr                  |

### Operator precedence

|Precedence | Operator        |Description                           | Associativity|
|-----------|-----------------|--------------------------------------|--------------|
|2          |`a++   a--`      |Suffix/postfix increment and decrement| Left-Right
|           |`type() type{}`  |Functional cast                       |
|           |`a()`            |Function call                         |
|           |`a[]`            |Subscript                             |
|           |`.     ->`       |Member access                         |
|3	    |`++a   --a`      |Prefix increment and decrement        | Right-to-left
|           |`+a   -a`        |Unary plus and minus                  |  
|           |`!   ~`          |Logical NOT and bitwise NOT           |
|           |`(type)`         |C-style cast                          |
|           |`*a`             |Indirection (dereference)             |
|           |`&a`             |Address-of                            |
|           |`sizeof`         |Size-of<sup>**1**</sup>               |
|           |`new   new[]`    |Dynamic memory allocation             |
|           |`delete delete[]`|Dynamic memory deallocation           |
|4          |`.*   ->* `      |Pointer-to-member                     |Left-to-right
|5          |`a*b   a/b   a%b`|Multiplication, division, and remainder|
|6          |`a+b   a-b`      |Addition and subtraction              |
|7          |`<<   >>`        |Bitwise left shift and right shift    |
|8          |`<   <=`         |For relational operators `<` and `≤` respectively|
|           |`>   >=`         |For relational operators `>` and `≥` respectively|
|9          |`==   !=`        |For relational operators `=` and `≠` respectively|
|10         |`a&b`            |Bitwise AND                           |
|11         |`^`              |Bitwise XOR (exclusive or)            |
|12         |`\|`             |Bitwise OR (inclusive or)             |
|13         |`&&`             |Logical AND                           |
|14         |`\|\|`           |Logical OR                            |
|15         |`a ? b : c`      |Ternary conditional<sup>**2**</sup>   |Right-to-left
|           |`throw`          |throw operator                        |
|           |`=`              |Direct assignment (provided by default for C++ classes)  |
|           |`+=   -=`        |Compound assignment by sum and difference                |
|           |`*=   /=   %=`   |Compound assignment by product, quotient, and remainder  |
|           |`<<=   >>=`      |Compound assignment by bitwise left shift and right shift|
|           |`&=   ^=   \|=`  |Compound assignment by bitwise AND, XOR, and OR          |
|16         |`,`              |Comma                                  |Left-to-right

* **<sup>1</sup>**: The operand of `sizeof` can't be a C-style type cast: the expression `sizeof (int) * p` is unambiguously interpreted as `(sizeof(int)) * p`, but **not** `sizeof((int)*p)`.
* **<sup>2</sup>**: The expression in the middle of the conditional operator (between ? and :) is parsed as if **parenthesized**: its precedence relative to `?:` is **ignored**.

#### Associativity

Operators that have the same precedence are bound to their arguments in the direction of their associativity.

For example the expressions:
* `a = b = c` is parsed as `a = (b = c)` and **not** as `(a = b) = c` because of *right-to-left* associativity of assignment. 
* `a + b - c` is parsed as `(a + b) - c` and **not** as `a + (b - c)` because of *left-to-right* associativity of addition and subtraction.

Associativity specification is redundant for unary operators and is only shown for completeness: unary prefix operators always associate right-to-left `(delete ++*p is delete(++(*p)))` and unary postfix operators always associate left-to-right `(a[1][2]++ is ((a[1])[2])++)`. 

Note that the associativity is meaningful for member access operators, even though they are grouped with unary postfix operators: `a.b++` is parsed `(a.b)++` and **not** `a.(b++)`.