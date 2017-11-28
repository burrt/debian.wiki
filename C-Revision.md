
## Basics

```c
char buf[2] = "";      // same as: char buf[10] = {0, 0};

char *p1 = "String";
char p2[] = "String";
char p3[7] = "String"; // NULL terminated

strncpy(p3, p2, sizeof(p1)-1); // strncpy doesn't auto NULL terminate
```

### printf

* `%6d`: print as a decimal integer with a width of at least 6 wide.
* `%4f`: print as a floating point with a width of at least 4 wide.
* `%.4f`: print as a floating point with a precision of four characters after the decimal point.
* `%3.2f`: print as a floating point at least 3 wide and a precision of 2.
* `%.10s`:  prints the string, but print only 10 characters of the string.
* `%-10s`: prints the string, but prints at least 10 characters. If the string is smaller “whitespace” is added at the end.


## Static variables

- A `static` variable **inside** a function keeps its value between invocations.
- A `static` **global** variable or a function is "seen" only in the file it's declared in

```c
void foo()
{
    int a = 10; static int sa = 10;
    a += 5;
    sa += 5;
    printf("a = %d, sa = %d\n", a, sa);
}

int main()
{
    int i;
    for (i = 0; i < 10; ++i)
        foo();
}

/* PRINTS:
a = 15, sa = 15
a = 15, sa = 20
a = 15, sa = 25
*/

int var1;         // has global scope and static allocation
static int var2;  // has file scope and static allocation
```

## Stack and Heap

```c
  char *ptr;                // Nothing allocated except sizeof(ptr)
  bool b = true;            // Allocated on the stack.
  char buffer[500];         // Create 500 bytes on the stack
  ptr = new char[500];       // Create 500 bytes on the heap - calls malloc
  delete pBuffer;           // void free(void *ptr);
```

## Prefix and Postfix operands

* Prefix operator `++x`, returns the value of its operand **after** adding one.
* Postfix operator `x++`, returns the value of its operand **before** adding one.

```c
int i = 10;
int j = ++i;  // j == 11
int k = i++;  // k == 11
```