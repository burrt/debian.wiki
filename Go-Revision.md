# Contents

* [Basics](#basics)
* Slices
* [Defers](#defers)

## Basics

[Compulsory docs link](#https://golang.org/doc/)

### Types

* `int`
* `float32, `float64`
* `bool`
* `string`
* `byte`: alias for `uint8`

```go
// programs by default are written in main

// importing multiple packages
import (
    "fmt"
    "math"
)

// declaring variables
var x, y = 1, 2
a, b := 3, 4
const c = 65  // not :=

// variables can be declared in an if stmt!
// they are only in the scope until the end of the if!
// notice no parens but must have {}
if v := 1; v = true {
    fmt.Println("Cool eh?")
} else {
    fmt.Println("Yeah")
}

// switch statement auto adds the break stmt!
// so it won't pass through multiple cases!
// it doesn't need a condition!
switch x := 1; x {
    case 1:
        fmt.Println("Yeah")
    case 2:
        fmt.Println("Never reached!")
    default:
        fmt.Println("Seems normal C")
}

// structs
type Vertex struct {
    X, Y int
}

var (
    v1 = Vertex{1, 2}  // has type Vertex
    v2 = Vertex{X: 1}  // Y:0 is implicit
    v3 = Vertex{}      // X:0 and Y:0
    p  = &Vertex{1, 2} // has type *Vertex
)

// arrays
var arr [10]string // literally an array of strings!
arr[0] = "start of"
arr[1] = "a super long string!"
primes := [6]int{2, 3, 5, 7, 11, 13}

// slices - list magic equivalent
// very efficient - basically pointers
s := []int{2, 3, 5, 7, 11, 13}
a := make([]int, x) // dynamic
a := make([]int, length, capacity) // dynamic


// if you specify a lower bound when slicing
// this will affect the capacity!
// otherwise specifying an upper bound doesn't!
s = s[1:] // cap -= 1
s = [:0] // no change in cap, only in len


// function declarations
// this syntax is to avoid the disgusting C function pointers
func swap(x, y string) (string, string) {
    return y, x
}

// main function
func main() {
    a, b := swap("hello", "world")  // like Python :D
    fmt.Println(a, b)
}


```

#### Printing

```go
s := "go is interesting"  // double quotes matter!
fmt.Printf("Type: %T, val: %v\n", 100, 100)
fmt.Printf("Type: %T, without quotes: %v, with quotes: %q\n", s, s, s)
%g
```

### Slices

Slices deserves its own space - really awesome data structure like lists in Python but better and a bit more magic.

```go
// extending a slice
// actually allocates in multiples of 2
var s []int            // len(0), cap(0)
s = append(s, 0, 1)    // len(3), cap(2)
s = append(s, 2, 3, 4) // len(5), cap(8)

```


### Defers

[See more here](#https://blog.golang.org/defer-panic-and-recover)
