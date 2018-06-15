# 繪圖影像

## 影像

* https://go-tour-zh-tw.appspot.com/methods/10

```go
package main

import (
	"fmt"
	"image"
)

func main() {
	m := image.NewRGBA(image.Rect(0, 0, 100, 100))
	fmt.Println(m.Bounds())
	fmt.Println(m.At(0, 0).RGBA())
}
```

## 練習

* 圖片 -- https://go-tour-zh-tw.appspot.com/methods/11

