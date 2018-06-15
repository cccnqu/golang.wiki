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

## map

map 的文法跟結構體文法相似，不過必須有鍵名。

```go
type Vertex struct {
	Lat, Long float64
}

...

m map[string]Vertex

...

var m = map[string]Vertex{
	"Bell Labs": Vertex{
		40.68433, -74.39967,
	},
	"Google": Vertex{
		37.42202, -122.08408,
	},
}
...
var m = map[string]Vertex{
	"Bell Labs": {40.68433, -74.39967},
	"Google":    {37.42202, -122.08408},
}
```

## 修改 map

* m[key] = elem // 插入或修改一個元素
* elem = m[key] // 獲得元素：
* delete(m, key) // 刪除元素：
* elem, ok = m[key] // 通過雙賦值檢測某個鍵存在：

如果 key 在 m 中， ok 為 true 。否則， ok 為 false ，並且 elem 是 map 的元素類型的零值。

同樣的，當從 map 中讀取某個不存在的鍵時，結果是 map 的元素類型的零值。

## 習題

* WordCount -- https://go-tour-zh-tw.appspot.com/moretypes/18
