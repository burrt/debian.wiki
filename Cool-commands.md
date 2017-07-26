### Misc commands

```
wc -l                               # word count, I always forget this one
egrep -i '^(COMP[29]041).*(\|F$)'   # standard cool regex
cut -d '|' -f2 file | sort | uniq   # -d delimiter, -f2 'group', and shit

```


### Hexdump etc.
```
    xxd -i file                  # will print output of file as a hex array in C!!
    hexdump -C file | less       # show ascii value on the right
    objdump -rD hello.elf | less # dump dissassembled ELF with relative
    readelf -a hello.elf         # show section header/tables etc.
```