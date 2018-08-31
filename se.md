# 軟體工程

* https://golang.org/doc/effective_go.html

```
$ go
Go is a tool for managing Go source code.

Usage:

        go command [arguments]

The commands are:

        build       compile packages and dependencies
        clean       remove object files and cached files
        doc         show documentation for package or symbol
        env         print Go environment information
        bug         start a bug report
        fix         update packages to use new APIs
        fmt         gofmt (reformat) package sources
        generate    generate Go files by processing source
        get         download and install packages and dependencies
        install     compile and install packages and dependencies
        list        list packages
        run         compile and run Go program
        test        test packages
        tool        run specified go tool
        version     print Go version
        vet         report likely mistakes in packages

Use "go help [command]" for more information about a command.

Additional help topics:

        c           calling between Go and C
        buildmode   build modes
        cache       build and test caching
        filetype    file types
        gopath      GOPATH environment variable
        environment environment variables
        importpath  import path syntax
        packages    package lists
        testflag    testing flags
        testfunc    testing functions

Use "go help [topic]" for more information about that topic.

```

## 程式格式化

* https://blog.golang.org/go-fmt-your-code

```
go fmt path/to/your/package
```

## API 文件產生

$ go doc ...

```
Doc comments work best as complete sentences, which allow a wide variety of automated presentations. 
The first sentence should be a one-sentence summary that starts with the name being declared.

// Compile parses a regular expression and returns, if successful,
// a Regexp that can be used to match against text.
func Compile(str string) (*Regexp, error) {
```

## 版本更新

https://blog.golang.org/introducing-gofix
https://talks.golang.org/2012/splash.article

```
$ gofix
```

## 轉為組合語言

* https://golang.org/doc/asm

```
$ cat x.go
package main

func main() {
	println(3)
}
$ GOOS=linux GOARCH=amd64 go tool compile -S x.go        # or: go build -gcflags -S x.go

--- prog list "main" ---
0000 (x.go:3) TEXT    main+0(SB),$8-0
0001 (x.go:3) FUNCDATA $0,gcargs·0+0(SB)
0002 (x.go:3) FUNCDATA $1,gclocals·0+0(SB)
0003 (x.go:4) MOVQ    $3,(SP)
0004 (x.go:4) PCDATA  $0,$8
0005 (x.go:4) CALL    ,runtime.printint+0(SB)
0006 (x.go:4) PCDATA  $0,$-1
0007 (x.go:4) PCDATA  $0,$0
0008 (x.go:4) CALL    ,runtime.printnl+0(SB)
0009 (x.go:4) PCDATA  $0,$-1
0010 (x.go:5) RET     ,
...
```

只輸出組合語言

https://godoc.org/rsc.io/tmp/go2asm

```
$ cat /tmp/x.go
    package p

    func f(x int) (y int) {
    	return x
    }
    $ go tool compile -S /tmp/x.go | go2asm
    #include "funcdata.h"

    TEXT ·f(SB), $0-16 // /tmp/x.go:3
    	NO_LOCAL_POINTERS
    	// FUNCDATA $0, gclocals·f207267fbf96a0178e8758c6e3e0ce28(SB) (args)
    	// FUNCDATA $1, gclocals·33cdeccccebe80329f1fdbee7f5874cb(SB) (no locals)
    	MOVQ       $-3689348814741910323, AX  // x.go:4
    	MOVQ       x+0(FP), CX
    	IMULQ      CX
    	ADDQ       CX, DX
    	SARQ       $3, DX
    	SARQ       $63, CX
    	SUBQ       CX, DX
    	MOVQ       DX, y+8(FP)
    	RET
    $
```

反過來

```
go tool objdump executable > disassembly
```
