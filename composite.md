# 複合結構

## struct

* https://go-tour-zh-tw.appspot.com/moretypes/1

```go
package main

import "fmt"

type Point struct {
	X int
	Y int
}

func main() {
	fmt.Println(Point{1, 2})
}

```

## 指標

Go有指針，但是沒有指針運算。

```go
package main

import "fmt"

type Vertex struct {
	X int
	Y int
}

func main() {
	p := Vertex{1, 2}
	q := &p
	q.X = 1e9
	fmt.Println(p)
}

```

結構與指標

```
package main

import "fmt"

type Vertex struct {
	X, Y int
}

var (
	p = Vertex{1, 2}  // has type Vertex
	q = &Vertex{1, 2} // has type *Vertex
	r = Vertex{X: 1}  // Y:0 is implicit
	s = Vertex{}      // X:0 and Y:0
)

func main() {
	fmt.Println(p, q, r, s)
}

```


## new

表達式 new(T) 分配了一個零初始化的 T 值，並返回指向它的指針。

```go
var t *T = new(T)
```

或

```go
t := new(T)
```

```go
package main

import "fmt"

type Vertex struct {
	X, Y int
}

func main() {
	v := new(Vertex)
	fmt.Println(v)
	v.X, v.Y = 11, 9
	fmt.Println(v)
}
```

