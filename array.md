# 陣列，字串與 slice

## 陣列 array

類型 [n]T 是一個有 n 個類型為 T 的值的陣列。

表達式 `var a [10]int` 定義變數 a 是一個有十個整數的陣列。

陣列的長度是其類型的一部分，因此陣列不能改變大小。 這看起來是一個制約，但是請不要擔心；Go 提供了更加便利的方式來使用陣列。

```go
package main

import "fmt"

func main() {
	var a [2]string
	a[0] = "Hello"
	a[1] = "World"
	fmt.Println(a[0], a[1])
	fmt.Println(a)
}
```

## Slice (動態陣列切片)

一個 slice 會指向一個陣列，並且包含了長度信息。

[]T 是一個元素類型為 T 的 slice。

對 slice 切片

* slice 可以重新切片，創建一個新的 slice 值指向相同的陣列。
* 表達式 s[lo:hi] 表示從 lo 到 hi-1 的 slice 元素，含兩端。因此
* s[lo:lo] 是空的，而 s[lo:lo+1] 有一個元素。

構造 slice : slice 由函式 make 創建。這會分配一個零長度的陣列並且返回一個 slice 指向這個陣列：

* a := make([]int, 5)  // len(a)=5

為了指定容量，可傳遞第三個參數到 make ：
* b := make([]int, 0, 5) // len(b)=0, cap(b)=5
* b = b[:cap(b)] // len(b)=5, cap(b)=5
* b = b[1:]      // len(b)=4, cap(b)=4

習題： https://go-tour-zh-tw.appspot.com/moretypes/13

