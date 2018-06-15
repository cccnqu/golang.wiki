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

### 緩衝channel :

channel可以是 帶緩衝的 。為 make 提供第二個參數作為緩衝長度來初始化一個緩衝 channel：

```go
ch := make(chan int, 100)
```

向緩衝 channel 發送數據的時候，只有在緩衝區滿的時候才會阻塞。當緩衝區清空的時候接受阻塞。

### range和close

發送者可以 close 一個channel來表示再沒有值會被發送了。接收者可以通過賦值語句的第二參數來測試channel是否被關閉：當沒有值可以接收並且channel已經被關閉，那麼經過

v, ok := <-ch

之後 ok 會被設置為 false 。

循環 `for i := range c` 會不斷從channel接收值，直到它被關閉。

注意： 只有發送者才能關閉channel，而不是接收者。向一個已經關閉的 channel 發送數據會引起 panic。 還要注意： channel 與文件不同；通常情況下無需關閉它們。只有在需要告訴接收者沒有更多的數據的時候才有必要進行關閉，例如中斷一個 range 。

### select

select 語句使得一個goroutine在多個通訊操作上等待。

select 會阻塞，直到條件分支中的某個可以繼續執行，這時就會執行那個條件分支。當多個都準備好的時候，會隨機選擇一個。

* https://go-tour-zh-tw.appspot.com/concurrency/5

```go
package main

import "fmt"

func fibonacci(c, quit chan int) {
	x, y := 0, 1
	for {
		select {
		case c <- x:
			x, y = y, x+y
		case <-quit:
			fmt.Println("quit")
			return
		}
	}
}

func main() {
	c := make(chan int)
	quit := make(chan int)
	go func() {
		for i := 0; i < 10; i++ {
			fmt.Println(<-c)
		}
		quit <- 0
	}()
	fibonacci(c, quit)
}
```

執行結果：

```
0
1
1
2
3
5
8
13
21
34
quit
```

### 默認選擇

當 select 中的其他條件分支都沒有準備好的時候，`default` 分支會被執行。

為了非阻塞的發送或者接收，可使用 default 分支：

```go
select {
  case i := <-c: // 使用 i
  default: // 從 c 讀取會阻塞
}
```


範例： https://go-tour-zh-tw.appspot.com/concurrency/6

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	tick := time.Tick(100 * time.Millisecond)
	boom := time.After(500 * time.Millisecond)
	for {
		select {
		case <-tick:
			fmt.Println("tick.")
		case <-boom:
			fmt.Println("BOOM!")
			return
		default:
			fmt.Println("    .")
			time.Sleep(50 * time.Millisecond)
		}
	}
}

```

執行結果：

```
    .
    .
tick.
    .
    .
tick.
    .
    .
tick.
    .
    .
tick.
    .
    .
BOOM!
```


## 練習

* 練習：等價二叉樹 -- https://go-tour-zh-tw.appspot.com/concurrency/7
* 練習：Web 爬蟲 -- https://go-tour-zh-tw.appspot.com/concurrency/9

