# 函數

## 函數

```go
package main

import "fmt"

func add(x, y int) int { // 也可以寫成 add := func (x, y int) int {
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

## 閉包 closure

Go 函式可以是閉包的。閉包是一個函式值，它來自函式體的外部的變數引用。函式可以對這個引用值進行訪問和賦值；換句話說這個函式被「綁定」在這個變數上。

例如，函式 adder 返回一個閉包。每個閉包都被綁定到其各自的 sum 變數上。

```go
package main

import "fmt"

func adder() func(int) int {
	sum := 0
	return func(x int) int {
		sum += x
		return sum
	}
}

func main() {
	pos, neg := adder(), adder()
	for i := 0; i < 10; i++ {
		fmt.Println(
			pos(i),
			neg(-2*i),
		)
	}
}
```

## 練習

* 斐波納契閉包 -- https://go-tour-zh-tw.appspot.com/moretypes/21
* 複數的立方根 -- https://go-tour-zh-tw.appspot.com/moretypes/22
