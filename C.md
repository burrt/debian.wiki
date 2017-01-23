## C Coding tips

#### Mallocing by reference

```c
#include <stdio.h>

int main(int argc, char** argv)
{
    unsigned char *input_image;
    unsigned int bmp_image_size = 262144;

    if(alloc_pixels(&input_image, bmp_image_size) == NO_ERROR)
        printf("\nPoint2: Memory allocated: %d bytes",_msize(input_image));
}

signed char alloc_pixels(unsigned char **ptr, unsigned int size) 
{ 
    signed char status = NO_ERROR; 
    *ptr = NULL; 
    *ptr = (unsigned char*)malloc(size); 
    if(*ptr== NULL) {
        printf("\nERROR: Memory allocation did not complete successfully!"); 
    } 
    printf("\nPoint1: Memory allocated: %d bytes",_msize(*ptr));
} 
```

#### Function pointers
- Useful for passing functions as parameters to a different function.

```c
/* Normal function */
int addInt(int n, int m) {
    return n+m;
}

/* Define a pointer to a function which receives 2 ints and returns an int: */
int (*functionPtr)(int,int);
functionPtr = &addInt;           // Now we can safely point to our function
int sum = (*functionPtr)(2, 3);  // sum == 5

/* Passing the pointer to another function is basically the same: */
int add2to3( int (*functionPtr)(int, int) ) 
{
    return (*functionPtr)(2, 3); // note function pointer is a parameter to add2to3
}

/* this is a function called functionFactory which receives parameter n
 * and returns a pointer to another function which receives two ints
 * and it returns another int */
int (*functionFactory(int n))(int, int) 
{
    printf("Got parameter %d", n);
    int (*functionPtr)(int,int) = &addInt;
    return functionPtr;
}

/* But it's much nicer to use a typedef: 
 * It's confusing at first but it's how to typedef function pointers */
typedef int (*myFuncDef)(int, int);

myFuncDef functionFactory(int n)     // notice only the parameter and func name is retained
{ 
    printf("Got parameter %d", n);
    myFuncDef functionPtr = &addInt; // Alternate is func_ptr = addInt;
    return functionPtr;
}
```


#### Indexing a 2D array with pointers

```c
    u8 l_matrix[10][20];    
    u8 (*matrix_ptr)[20] = l_matrix;

    matrix_ptr[0][1] = ...;
```

#### Using diff

```
    diff -y fileA.txt fileB.txt | colordiff
```

#### Hexdump and xxd and objdump
```
    xxd -i file                  # will print output of file as a hex array in C!!
    hexdump -C file | less       # show ascii value on the right
    objdump -Dr hello.elf | less # dump dissassembled ELF with relative
    readelf -a hello.elf         # show section header/tables etc.
```

#### Debugging
```c
void foo ()
{
    // Built-in MACROS
    // __FILE___ and ___line___ are existing macros
    printf("Debug print: inside %s; at line %d\n", __FILE__, ___line___);   
}
```

```c
#include <stdio.h>
#include <string.h>
#include <errno.h>

int ret = execv("..");
printf("ERROR: %s\n", strerror(errno));
```

#### Common variables

###### continue statement
```c
   /* do loop execution */
   do {
      if( a == 15) {
         a = a + 1;
         continue;       /* skip the iteration */
      }
      printf("value of a: %d\n", a);
      a++;
   } while( a < 20 );
```

###### C variables
```c
    Type 	        Storage size 	Value range
    char 	        1 byte 	        -128 to 127 or 0 to 255
    unsigned char 	1 byte 	        0 to 255
    signed char 	1 byte 	        -128 to 127
    int 	        2 or 4 bytes 	-32,768 to 32,767 or -2,147,483,648 to 2,147,483,647
    unsigned int 	2 or 4 bytes 	0 to 65,535 or 0 to 4,294,967,295
    short 	        2 bytes 	    -32,768 to 32,767
    unsigned short 	2 bytes 	    0 to 65,535
    long 	        4 bytes 	    -2,147,483,648 to 2,147,483,647
    unsigned long 	4 bytes 	    0 to 4,294,967,295
    
    45U             // is an unsigned int constant. 
    45UL            // is an unsigned long int
    
    // Floats
    float 	        4 byte 	        1.2E-38 to 3.4E+38 	    6 decimal places
    double 	        8 byte 	        2.3E-308 to 1.7E+308 	15 decimal places
    long double 	10 byte 	    3.4E-4932 to 1.1E+4932 	19 decimal places

```
