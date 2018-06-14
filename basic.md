# Go 語言 -- 基礎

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

## 短聲明 := 

```go
package main

import "fmt"

func main() {
	var i, j int = 1, 2
	k := 3
	c, python, java := true, false, "no!"

	fmt.Println(i, j, k, c, python, java)
}

```

## 機本型態

* int, int8, int16, int32, int64, unit, unit8, unit16, unit32, unit64, unitptr
* bool, string, byte, rune, float32, float64, complex64, complex128

## 類型轉換

類型轉換: 表達式 T(v) 將值 v 轉換為類型 T 。

```go
var i int = 42
var f float64 = float64(i)
var u uint = uint(f)
```

或者，更加簡單的形式：

```
i := 42
f := float64(i)
u := uint(f)
```
