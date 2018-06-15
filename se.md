# 軟體工程

* https://golang.org/doc/effective_go.html

## API 文件產生

$ go doc ...

```
Doc comments work best as complete sentences, which allow a wide variety of automated presentations. 
The first sentence should be a one-sentence summary that starts with the name being declared.

// Compile parses a regular expression and returns, if successful,
// a Regexp that can be used to match against text.
func Compile(str string) (*Regexp, error) {
```

