## Random stuff

#### Exiting VIM - holy ****
`$ :wq` or `$ :x`

#### Making scripts 

* Create your `~/bin` directory
* In your `.bashrc`, add it to your `PATH=$PATH:~/bin`
* Add a shebang `!#/bin/bash` to your script 
* Give it exec permissions: `chmod +x script`


#### Clear the Terminal's search history
```
    history -c      # or 
    reset
```

#### STDIN etc.

|Integer value 	      | Name 	        | <unistd.h> symbolic constant | <stdio.h> file stream |
| ------------------  | ----------------|------------------------------|-----------------------|
|0 	                  | Standard input  |	STDIN_FILENO               | stdin                 |
|1 	                  | Standard output |	STDOUT_FILENO              | stdout                |
|2 	                  | Standard error  |	STDERR_FILENO              | stderr                |
