### Some useful stuff

```bash
for file in *.JPG *.jpeg
    do mv -- "$file" "${file%.*}.jpg"
done
```

```bash
for file in *.junk
    do rm "$file"
done
```

### Portable way

```bash
#!/bin/sh
value=`cat config.txt`
echo "$value"
```

### Bash method

Don't use `cat` in `bash` for some reason?

```bash
  #!/usr/bin/env bash
  value=$(<config.txt)
  echo "$value"
```

### Incrementing variables

`var=$((var+=1))`

### Basic

```bash
# If statement
if COMMANDS; then 
    OTHER COMMANDS
elif COMMANDS; then
    OTHER COMMANDS
else
    OTHER COMMANDS
fi

# Loops
for (( i=10; i > 0; i-- ))
    do echo "$i empty cans of beer."
done

for i in {10..1}
    do echo "$i empty cans of beer."
done
```


