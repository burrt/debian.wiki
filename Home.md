#### Exiting VIM - holy ****
`:wq` or `:x`

#### Weird way to do if statements

```c
// condition ? first_expression : second_expression;  
int x = (1 == 1) ? 1 : 2;
```

#### Post and Pre-increment 

```c
int x = 2, y = 3, z = 1;

int result = y++ + z-- + x++;
              3     1      2  = 6

//if you perform this again

int result2 = y++ + z-- + x++;
               4     0      3  = 7

// Operator++ returns the original value, before incrementing the variable.
// ++operator returns the incremented value
```


#### Export PATH in .bashrc

`export PATH=$PATH:~/opt/bin:~/opt/node/bin`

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

#### File handlers

|Integer value    | Name 	    | <unistd.h> symbolic constant | <stdio.h> file stream |
| --------------  | ----------------|------------------------------|-----------------------|
|0 	          | Standard input  |	STDIN_FILENO               | stdin                 |
|1 	          | Standard output |	STDOUT_FILENO              | stdout                |
|2 	          | Standard error  |	STDERR_FILENO              | stderr                |

#### Bitwise operations

| Operator | Description | 
| -------  | ------      | 
| `&`      | AND         |
| `|`      | OR          |
| `^`      | XOR         |
| `~`      | 1's Comp    |
| `<<`     | L shift     |
| `>>`     | R shift     |

