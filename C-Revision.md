# Revision 

## Big-O

- We express complexity using big-O notation
- Represents the asymptotic **worst case** (unless stated otherwise) time complexity
- Big-O expressions do not have constants or low-order terms as when n gets larger these do not matter
    - For example: For a problem of size n, if the cost ofthe worst case is
        (1.5)n<sup>2</sup> +3n +10
        in **Big-O notation** would be O(n<sup>2</sup>)
- **All** logarithmic function are in the same class **O(log(n))**
    - eg. O(log<sub>2</sub>(n)) = O(log<sub>3</sub>(n))= .... (since log<sub>b</sub>(a) * log<sub>a</sub>(n) = log<sub>b</sub>(n))

##### Most algorithms call into one of the following:

- f(N) = 1          : constant - instructions in the program are executed a fixed number of times, **independent** of the N
- f(N) = log(N)     : logarithmic - some divide & conquer algorithms with trivial splitting and combining operations
- f(N) = N          : linear - every element of the input has to be processed, usually in a straight forward way
- f(N) = N*log(N)   : Divide &Conquer algorithms where splitting or combining operation is proportional to the input
- f(N) = N<sup>2</sup>        : quadratic. Algorithms which have to compare each input value with every other input value. 
- f(N) = N<sup>3</sup>        : cubic, only feasible for very small problem sizes
- f(N) = 2<sup>N</sup>        : exponential, of almost no practical use


|n  |log(n)| n*log(n) | n<sup>2</sup> | 2<sup>n</sup>  |
|---|:-----|:---------|:----|:---      |
|10 |   4  | 40       | 100 |1024      |
|100|   7  | 700      |10000|1.3E+30   |

--

## Binary trees

- k=2; each node has 2 children (left, right)
- n node Binary tree has:
    - degenerate: n-1 levels (this is not the same as "un-balanced")
    - balanced: log<sub>2</sub>(n)
- recursive search for insertion of node
- Breadth/Depth traversals
- 

## Static variables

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

## Stack and Heap

```c
  char *ptr;                // Nothing allocated except sizeof(ptr)
  bool b = true;            // Allocated on the stack.
  char buffer[500];         // Create 500 bytes on the stack
  ptr= new char[500];       // Create 500 bytes on the heap - calls malloc
  delete pBuffer;           // void free(void *ptr);
```

## Prefix and Postfix operands

* **Prefix** version (expression ++i), the value of i is incremented, and the value of the **expression** is the **new value of i**.
* **Postfix** version (i++), the **expression** takes on the **original value of i**, and then i is incremented.

```c
int i = 10;
int j = ++i;
int k = i++;
// j == 11
// k == 11
// i == 12.
```