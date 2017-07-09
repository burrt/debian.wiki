* **Access time**: is the time between when a read is requested and when the desired word arrives
* **Cycle time**: is the *minimum* time between requests to memory.
* Cycle > access when the memory needs the address lines to be stable between accesses.

## Architecture

* Harvard
* von Neumann

### Harvard

* separate storage and signal pathways for instructions and data.

### von Neumann 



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

## Memory types

### DRAM

* Dynamic Random Access Memory - **volatile**
* Needs to be dynamically refreshed (uses only a single transistor - can be unstable) at a certain interval e.g. 8ms
* Access time > cycle time

### SRAM

* Static Random Access Memory

* Memory doesn't need to be refreshed since it uses 6 transistors to store a bit.
* This means that devices can enter a low power mode and SRAM itself needs very little power to retain its memory.

### Flash memory

* Flash doesn't need to be refreshed and is **non-volatile**.
* Its read-access times is comparable to DRAM however its write times can be 10-100 times slower.
