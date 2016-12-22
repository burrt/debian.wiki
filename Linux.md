
## Static, shared, dynamic libraries


## ABI - Application Binary Interface
* Is the interface between two program modules, one of which is often a library or operating system, at the level of machine code. 
* An ABI determines such details as how functions are called and in which binary format information should be passed from one program component to the next, or to the OS eg. system call.
* Adhering to ABIs (which may or may not be officially standardized) is usually the job of the compiler, OS or library writer, but application programmers may have to deal with ABIs directly when writing programs in a mix of programming languages, using foreign function call interfaces between them.
* ABIs differ from application programming interfaces (APIs), which similarly define interfaces between program components, but at the source code level.

#### Responsible for:
* the sizes, layout, and alignment of data types
* the calling convention, which controls how functions' arguments are passed and return values retrieved; 
    * eg. whether all parameters are passed on the stack or some are passed in registers, which registers are used for which function parameters 
    * whether the first function parameter passed on the stack is pushed first or last onto the stack
* how an application should make system calls to the operating system and, if the ABI specifies direct system calls rather than procedure calls to system call stubs, the system call numbers
* in the case of a complete operating system ABI, the binary format of object files, program libraries and so on.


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

## ELF

#### Consists of these main sections:
1. ELF Header
    * Specifics the arch, machine, endianness, 32/64 bitness
    * Specifes where the SHT, PHT are located
2. Program Header Table
    * The program header table tells the system how to create a process image. 
    * It is found at file offset *e_phoff*, and consists of *e_phnum* entries, each with size *e_phentsize*
3. All the sections - .text, .data, .bss etc.
    * The ELF binary contains all the necessary data to execute
    * Libraries can be compiled within the ELF with the `-static` flag
4. Section Header Table
    * This lists all the different sections and where they are found
    * Also lists the virtual addresses they are mapped to, type of section eg. ALLOC


