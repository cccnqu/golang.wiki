## Hello.go

* https://go-tour-zh-tw.appspot.com/welcome/1

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, 世界")
}
```

## 多重指定

```go
package main

import "fmt"

var i, j int = 1, 2
var c, python, java = true, false, "no!"

func main() {
	fmt.Println(i, j, c, python, java)
}

```

## 套件

在 Go 中，首字母大寫的名稱是被導出的。

Foo 和 FOO 都是被導出的名稱。名稱 foo 是不會被導出的。

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	fmt.Println(math.pi) // 錯誤，小寫變數是不會被導出的 ...
}
```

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