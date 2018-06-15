# 平行處理

## Goroutine

goroutine 是由Go運行時環境管理的輕量級線程。

go f(x, y, z)

開啟一個新的 goroutine 執行

f(x, y, z)

f ， x ， y 和 z 是當前goroutine中定義的，但是在新的goroutine中運行 f 。

goroutine 在相同的地址空間中運行，因此訪問共享記憶體必須進行同步。sync 提供了這種可能，不過在Go中並不經常用到，因為有其他的辦法。（在接下來的內容中會涉及到。）

* https://go-tour-zh-tw.appspot.com/concurrency/1

```go
package main

import (
	"fmt"
	"time"
)

func say(s string) {
	for i := 0; i < 5; i++ {
		time.Sleep(100 * time.Millisecond)
		fmt.Println(s)
	}
}

func main() {
	go say("world")
	say("hello")
}

```

執行結果

```
world
hello
hello
world
world
hello
hello
world
world
hello
```

## Channel

channel是有類型的管道，可以用channel操作符 <- 對其發送或者接收值。

```go
ch <- v    // 將 v 送入 channel ch。
v := <-ch  // 從 ch 接收，並且賦值給 v。（「箭頭」就是數據流的方向。）
```

和map與slice一樣，channel使用前必須創建：

```go
ch := make(chan int)
```

默認情況下，在另一端準備好之前，發送和接收都會阻塞。這使得goroutine可以在沒有明確的鎖或競態變數的情況下進行同步。

* https://go-tour-zh-tw.appspot.com/concurrency/2

```go
package main

import "fmt"

func sum(a []int, c chan int) {
	sum := 0
	for _, v := range a {
		sum += v
	}
	c <- sum // send sum to c
}

func main() {
	a := []int{7, 2, 8, -9, 4, 0}

	c := make(chan int)
	go sum(a[:len(a)/2], c)
	go sum(a[len(a)/2:], c)
	x, y := <-c, <-c // receive from c

	fmt.Println(x, y, x+y)
}
```

執行結果：

```
-5 17 12
```
