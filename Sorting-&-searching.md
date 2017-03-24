## Definitions

* **'In place'**: `O(1)`, they do not need extra resources beyond the items that are given ie. no new data structures.
* **Recursive**: can be both eg. merge
* **Stability**: if duplicate values are kept in the *same* order after being sorted.
* **Adaptability**: if the input is partially sorted, it *affects* the running time.
* **Comparison**: it if only examines the data only by using a direct comparison symbol.


# Big-O

* Represents the asymptotic **worst case** (unless stated otherwise) time complexity
* Big-O expressions do not have constants or low-order terms as when **n** gets larger these do not matter
  * ie. 1.5n<sup>2</sup> + 3n + 10 is in Big-O: O(n<sup>2</sup>)
* **All** logarithmic function are in the same class **O(log(n))**
  * ie. O(log<sub>2</sub>(n)) = O(log<sub>3</sub>(n))= equivalent below
  * log<sub>b</sub>(a) * log<sub>a</sub>(n) = log<sub>b</sub>(n)

## Most algorithms call into one of the following:

* O(1): 
  * **constant** - instructions in the program are executed a fixed number of times, **independent** of the `n`
* O(log(n)):
  * **logarithmic** - some divide & conquer algorithms with trivial splitting and combining operations
* O(n):
  * **linear** - every element of the input has to be processed, usually in a straight forward way.
* O(nlog(n)):
  * divide & conquer algorithms where splitting/combining operation is proportional to the input.
  * merge, heapm quick
* O(n<sup>2</sup>):
  * **quadratic** - algorithms which have to compare each input value with every other input value. 
  * bubble, insertion, selection
* O(n<sup>3</sup>):
  * **cubic** - only feasible for very small problem sizes
* O(2<sup>N</sup>):
  * **exponential** - of almost no practical use

|n  |log(n)| n*log(n) | n<sup>2</sup> | 2<sup>n</sup>  |
|---|:-----|:---------|:--------------|:---------      |
|10 |   4  | 40       | 100           |1024            |
|100|   7  | 700      |10000          |1.3E+30         |

## Sorts

| Sort       | Complexity          | Features |
| ---------- | ----------          | -------- |
|bubble      | O(n<sup>2</sup>)    | Comparison <br> Adaptive <br> Stable <br> In-place |
|insertion   | O(n<sup>2</sup>)    | Adaptive <br> Stable <br> In-place |
|selection   | O(n<sup>2</sup>)    | Non-adaptive <br> Stability depends <br> In-place|
|merge       | O(nlog(n))          | Non-adaptive <br> Non-stable <br> In-place |
|heap        | O(nlog(n))          | Non-adaptive <br> Non-stable <br> In-place |
|quick       | O(nlog(n))          | Adaptive <br> Stability depends |

### Bubble

### Insertion

### Selection

### Merge

### Heap

### Quick

# Binary trees

- k=2; each node has 2 children (left, right)
- n node Binary tree has:
    - degenerate: n-1 levels (this is not the same as "un-balanced")
    - balanced: log<sub>2</sub>(n)
- recursive search for insertion of node
- Breadth/Depth traversals
- 