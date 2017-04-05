# Static variables

- A static variable **inside** a function keeps its value between invocations.
- A static **global** variable or a function is "seen" only in the file it's declared in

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

# Stack and Heap

```c
  char *ptr;                // Nothing allocated except sizeof(ptr)
  bool b = true;            // Allocated on the stack.
  char buffer[500];         // Create 500 bytes on the stack
  ptr= new char[500];       // Create 500 bytes on the heap - calls malloc
  delete pBuffer;           // void free(void *ptr);
```

# Prefix and Postfix operands

* **Prefix** version (expression ++i), the value of i is incremented, and the value of the **expression** is the **new value of i**.
* **Postfix** version (i++), the **expression** takes on the **original value of i**, and then i is incremented.

A better explanation:

* Prefix operator `(++x)`, returns the value of its operand **after** adding one
* Postfix operator `(x++)`, returns the value of its operand **before** adding one.
```c
int i = 10;
int j = ++i;
int k = i++;
// j == 11
// k == 11
// i == 12.
```