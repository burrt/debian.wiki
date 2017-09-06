## IPv6

`aaaa::212:4b00:a4c:1706`

## Frequent commands

```
make TARGET=srf06-cc26xx BOARD=sensortag/cc2650
make prog

sudo ~/contiki-git/tools/tunslip6 -B 115200 -s /dev/ttyACM0 aaaa::1/64

sudo /home/comp6733/uniflash_3.4/eclipse/uniflash

```

## Changing channel

```
~/contiki-git/platform/srf06-cc26xx/contiki-conf.h
```