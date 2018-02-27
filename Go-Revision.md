# Contents

* [Basics](#basics)
* [Defers](#defers)

## Basics

[Compulsory docs link](#https://golang.org/doc/)

### Types

* `int`
* `float64`
* `bool`
* `string`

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

### Defers

[See more here](#https://blog.golang.org/defer-panic-and-recover)
