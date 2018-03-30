* Package `testing` provides support for automated testing of Go packages.

* We have defined an exported function called `Sum` which takes in two integers and adds them together.

```go
package main

func Sum(x int, y int) int {
    return x + y
}

func main() {
    Sum(5, 5)
}
```
* We then write our test in a separate file. The test file can be in a different package (and folder) or the same one (main).

*  Here's a unit test to check addition:
```go
package main

import "testing"

func TestSum(t *testing.T) {
    total := Sum(5, 5)
    if total != 10 {
       t.Errorf("Sum was incorrect, got: %d, want: %d.", total, 10)
    }
}
```