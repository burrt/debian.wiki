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