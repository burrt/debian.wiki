### Exiting VIM

`:wq` or `:x`

### Ternary operator in C

```c
int x = (true) ? 1 : 2; // boolean_expr ? true : false;  
((i < 3) ? i : j) = 7;  // more fucked up example
```

### Generate sha-256

```bash
sha256sum file | diff - shafile
```

### Export PATH in .bashrc

`export PATH=$PATH:~/opt/bin:~/opt/node/bin`

### Adding user to another group

`usermod -aG additional_groups username`
* Be sure you don't omit the `-a` flag, otherwise it will also remove the user from groups not in `additional_groups`
* List of groups in `/etc/groups`

### Making scripts

* Create your `~/bin` directory
* In your `.bashrc`, add it to your `PATH=$PATH:~/bin`
* Add a shebang `#!/bin/bash` to your script 
    * Better to use `#!/usr/bin/env bash`?
* Give it exec permissions: `chmod +x script`

### Clear the terminal's search history

`history -c` or `reset`

### Time command: real, user, sys

* **User**: for loops etc. no syscalls
* **System**: time spend in syscalls: read/write/fork etc.
* **Real**: User + System
    * Sometimes not exact; `fork()`, the program might not be "executing" at all

### Redirection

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

