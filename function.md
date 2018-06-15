# 函數

## 函數

```go
package main

import "fmt"

func add(x int, y int) int { // 也可以寫成 func add(x, y int) int {
	return x + y
}

func main() {
	fmt.Println(add(42, 13))
}

```

## 參數

* https://go-tour-zh-tw.appspot.com/basics/6

可以返回多個值

```go
package main

import "fmt"

func swap(x, y string) (string, string) {
	return y, x
}

func main() {
	a, b := swap("hello", "world")
	fmt.Println(a, b)
}
```

返回值也可命名

```go
package main

import "fmt"

func split(sum int) (x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return
}

func main() {
	fmt.Println(split(17))
}

```

