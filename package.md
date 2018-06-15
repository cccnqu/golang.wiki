# 套件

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

