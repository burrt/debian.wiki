
## UART - Universal Asynchronous Receiver/Transmitter

- translates between parallel and serial forms (eg. serial port, store in shift register)
- so data from a serial port can be stored in a buffer (before OS interrupts and attempts to read/flush this buffer)
- can be two/one way: simplex (one way), full duplex (both devices can transfer), half duplex (devices take turn in transfer)


## Endianness

#### Big Endian
* Big-End or MSB to low address
* Assuming byte aligned ie. if it were word aligned - there wouldn't be a change to the example below

```
0x11223300 : aabbccdd // byte aligned

address     offset
            00 01 02 03
0x11223300: aa bb cc dd
```

#### Little Endian
* Little-End or LSB to low address

```
0x11223300 : aabbccdd // byte aligned

address     offset
            00 01 02 03
0x11223300: dd cc bb aa
```

## Byte/word addressing

* Byte addressable: 
    * Consider a 16–bit address space = 2^16 (65,536) addressable entities
* The maximum address space size would depend on the size of the addressable entity.
    * 8-bit Byte Addressable   64 KB  - each address = 1 byte
    * 16-bit Word Addressable  128 KB - each address = 2 bytes
    * 32-bit Word Addressable  256 KB - each address = 4 bytes

```c
// 8-bit Byte addressable
 -------------------------------
|  0x00 | 0x01  | 0x02  | 0x03  | 
 -------------------------------
 
 // 16-bit word addressable
 -------------------------------
|       0x00    |      0x01     |  // so essentially 2*64K
 -------------------------------
 
 // 32-bit Word addressable
 -------------------------------
|             0x00              |  // so essentially 4*64K
 -------------------------------
```