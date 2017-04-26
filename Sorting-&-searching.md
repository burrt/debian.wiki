## Definitions

Sorting:

* **'In place'**: `O(1)`, they do not need extra resources beyond the items that are given ie. no new data structures.
* **Recursive**: can be both eg. merge
* **Stability**: if duplicate values are kept in the *same* order after being sorted.
* **Adaptability**: if the input is partially sorted, it *affects* the running time.
* **Comparison**: it if only examines the data only by using a direct comparison symbol.

Searching:

* **Completeness**: does it always find a solution if one exists?
* **Time complexity**: number of nodes generated/expanded.
* **Space complexity**: maximum number of nodes in memory.
* **Optimality**: does it always find a least-cost solution?
* **Frontier**:  nodes in queue to be explored.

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

---

# Sorts

| Sort       | Complexity          | Features                                             |
| ---------- | ----------          | --------------------------------------------------   |
|bubble      | O(n<sup>2</sup>)    | Comparison   <br> Adaptive <br> Stable <br> In-place |
|insertion   | O(n<sup>2</sup>)    | Adaptive     <br> Stable   <br> In-place             |
|selection   | O(n<sup>2</sup>)    | Non-adaptive <br> Stability depends   <br> In-place  |
|merge       | O(nlog(n))          | Non-adaptive <br> Non-stable   <br> In-place         |
|heap        | O(nlog(n))          | Non-adaptive <br> Non-stable   <br> In-place         |
|quick       | O(nlog(n))          | Adaptive     <br> Stability depends                  |

### Bubble

### Insertion

### Selection

### Merge

### Heap

### Quick

---

# Searching

Two different types:
* **Uninformed** search can only distinguish goal states from non-goal states.
  * Breadth First Search
  * Uniform Cost Search
  * Depth First Search
  * Depth Limited Search
  * Iterative Deepening Search

* **Informed** search strategies use heuristics to try to get 'closer' to the goal.
  * A* search

Time and space complexity are measured in terms of:
* `b` – maximum branching factor of the search tree
* `d` – depth of the least-cost/optimal/shallowest solution
* `m` – maximum depth of the state space (may be infinite)

## Breadth First Search

* Expand **all** nodes on the level **before* looking at the next level.
* It doesn't take into account of distances - it follows the shallowest node!

| Attribute  | Explanation                                                                     |
|------------|---------------------------------------------------------------------------------|
| Complexity |**Yes**. The shallowest goal must be at some fixed depth `d` . It will be found before any deeper nodes are expanded (assuming `b` is finite).|
| Time       |  1 + b + b<sup>2</sup> + b<sup>3</sup> + ... + b<sup>d</sup> = (b<sup>d+1</sup> − 1)/(b − 1) = **O(b<sup>d</sup>)**|
| Space      | **O(b<sup>d</sup>)**: keeps every node in memory; generate all nodes up to level `d`|
| Optimal    | Yes, but **only** if all actions have the same cost |
|Other       | **Space** is the big problem for Breadth-First Search; it grows exponentially with **depth!** |

| Type       | Data structure                                      |
|------------|-----------------------------------------------------|
| Frontier   | FIFO |
| Queue      | d|


## Uniform Cost Search

* Takes into account of distances.
* Maintains a list of the minimum distance before the goal is reached.
* Once the queue of **un-discovered** nodes have been popped, 

| Attribute  | Explanation                                                                     |
|------------|---------------------------------------------------------------------------------|
|Complete    | Yes, if `b` is finite and step cost  for some |
|Time        | O(b<sup>⌈C∗/e⌉</sup>) where C<sup>∗</sup> = cost of optimal solution, and assume every action costs at least ε |
|Space       |O(b<sup>⌈C<sup>∗</sup>/e⌉</sup>) where b<sup>⌈C<sup>∗</sup>/e⌉</sup> = b<sup>d</sup> if **all step costs are equal**
|Optimal     |  Yes, it will always find the shortest-distance path.|

| Type       | Data structure                                      |
|------------|-----------------------------------------------------|
|Frontier    | d|

## Depth First Search

* It doesn't care about the optimal path - it traverses the tree to the deepest levels - this `m` could be infinite.
* It it reaches a **dead end** or a node it has already visited - it will **mark** that path as invalid.
* This saves space since it doesn't need to keep track of global state. 
* Stack based implementation.

| Attribute  | Explanation                                                                     |
|------------|---------------------------------------------------------------------------------|
|Complete    |No! fails in infinite-depth spaces, spaces with loops; modify to avoid repeated <br>states along path ⇒ complete in finite spaces                                                                      |
|Time        |**O(b<sup>m</sup>)** - terrible if `m` is much larger than `d` but if solutions are **dense**, may be much faster than breadth-first                                               |
|Space       |**O(bm)**, i.e. linear space!
|Optimal     |No, can find sub-optimal solutions first                  |


| Type       | Data structure                                      |
|------------|-----------------------------------------------------|
| Frontier   | Stack based - LIFO |

## Depth First Search (limited)

* Expands nodes like Depth First Search but imposes a cutoff on the maximum depth of path - `k`.
* How to pick a good limit?

| Attribute  | Explanation                                         |
|------------|-----------------------------------------------------|
|Complete    |Yes - no infinite loops anymore                      |
|Time        |**O(b<sup>k</sup>)** where `k` is the depth limit    |
|Space       |**O(bk)** i.e. linear space similar to DFS           |
|Optimal     | No, can find sub optimal solutions first            |

| Type       | Data structure                                      |
|------------|-----------------------------------------------------|

## Iterative Deepening Search

* Problem with Limited DFS: what if **solution** is deeper than `k`? - increase `k` iteratively.
* Summary:
  * Start with `k=1` - we get the root node, it is not the goal
  * Restart search with `k=2` i.e. maximum depth, so assume `b=2`, 3 nodes expanded.
  * Restart search with `k=3` and so on until we reach the goal node.
  * The idea is that you **will **repeat already expanded nodes e.g. the root node - assuming it's not the goal.
  * This incurs a little overhead but you eliminate the non-completeness. It also combines some of the benefits of BFS and DFS.


| Attribute  | Explanation                                         |
|------------|-----------------------------------------------------|
|Complete    |Yes                     |
|Time        |**O(b<sup>d</sup>)**   |
|Space       |**O(bd)**      |
|Optimal     | Yes, if step costs are identical        |

| Type       | Data structure                                      |
|------------|-----------------------------------------------------|


## Greedy Search

* Computes the path based **only** on the heuristic e.g. the straight line distance.
* It is an informed search but is greedy!

| Attribute  | Explanation                                         |
|------------|-----------------------------------------------------|
|Complete    |Yes - no infinite loops anymore                      |
|Time        |**O(b<sup>k</sup>)** where `k` is the depth limit    |
|Space       |**O(bk)** i.e. linear space similar to DFS           |
|Optimal     | No, can find sub optimal solutions first            |

| Type       | Data structure                                      |
|------------|-----------------------------------------------------|

## A* Search

* It is optimal.
* It uses the following: `f(n) = g(n) + h(n)` where:
  * `g(n)` is the distance
  * `h(n)` is the heuristic e.g. the straight line distance from the node `n` to the **goal**
* Space or memory can be an issue 

| Attribute  | Explanation                                                               |
|------------|---------------------------------------------------------------------------|
|Complete    |Yes – unless there are infinitely many nodes with **f(n) ≤ C<sup>*</sup>** |
|Time        |Number of nodes for which **f(n) ≤ C<sup>*</sup>** (exponential)           |
|Space       |Exponential - keeps all nodes is memory                                    |
|Optimal     |Yes - assuming `h(n)` is admissible                                        |

| Type       | Data structure                                         |
|------------|-----------------------------------------------------|

## Iterative Deepening A* Search

* A low memory variant of A* - nodes are still expanded with `f(n) = g(n) + h(n)`
* This function will be limited to a certain **cut-off/threshold**
  * This threshold - like IDS, increases iteratively
* IDA* is asymptotically as efficient as A* for domains where the number of states grows exponentially.

| Attribute  | Explanation                                                           |
|------------|-----------------------------------------------------------------------|
|Complete    |Yes – unless there are infinitely many nodes with f(n) ≤ C<sup>*</sup> |
|Time        |Number of nodes for which f(n) ≤ C<sup>*</sup> (exponential)           |
|Space       |Exponential - keeps all nodes is memory                                |
|Optimal     |Yes - assuming `h(n)` is admissible                                    |

| Type       | Data structure                                         |
|------------|-----------------------------------------------------|

---

# Binary trees

- k=2; each node has 2 children (left, right)
- n node Binary tree has:
    - degenerate: n-1 levels (this is not the same as "un-balanced")
    - balanced: log<sub>2</sub>(n)
- recursive search for insertion of node
- Breadth/Depth traversals
- 