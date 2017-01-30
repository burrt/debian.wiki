# Handy bash/sh tips

### Portable way

```bash
#!/bin/sh
value=`cat config.txt`
echo "$value"
```

### Bash method
- don't use `cat` in `bash` for some reason?
```bash
  #!/bin/bash
  value=$(<config.txt)
  echo "$value"
```

### Incrementing variables

`var=$((var+=1))`


