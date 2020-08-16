## important guides

[Effective Go](https://golang.org/doc/effective_go.html)

[Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments) - list of stock comments (like numbering jokes)


## naming and directory conventions

https://blog.golang.org/package-names

https://golang.org/cmd/go/#hdr-Import_path_syntax

https://golang.org/cmd/go/#hdr-Remote_import_paths

| package statement | | import in client code | symbol in client code |
| -- | -- | -- | -- |
| `package somerepo` | | `import "github.com/user/somerepo"` | `somerepo` |
| `package somepackage` | | `import "github.com/user/somerepo/somepackage/v7"` | `somepackage` |
| `package assert` | | `import "github.com/stretchr/testify/assert"` | `assert` |
| `package assert` | | `import othername "github.com/stretchr/testify/assert"` | `othername` |
| `package quux` | | `import "github.com/user/somerepo/foo/bar"` | `quux` |
| `package potato` | | `import "github.com/user/awkwardly-named-repo"` | `potato` |
| `package potato` | | `import othername "github.com/user/awkwardly-named-repo"` | `othername` |

https://blog.golang.org/organizing-go-code
> The last element of the import path is typically the same as the package name. For instance, the import path "net/http" contains package `http`. This is not a requirement - you can make them different if you like - but you should follow the convention for predictability's sake: a user might be surprised that `import "foo/bar"` introduces the identifier `quux` into the package name space.

https://golang.org/cmd/go/#hdr-Internal_Directories - `internal` subdirectory means code is importable only by code under the parent directory.


## local development

`go get github.com/myaccount/myrepo` clones using "https" git remote not "ssh", so `git push` requires setting up a [personal access token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) first

(maybe use [non-public modules](https://golang.org/cmd/go/#hdr-Module_configuration_for_non_public_modules)? `GOPRIVATE=github.com/myaccount`)


## testing

https://github.com/stretchr/testify - handy tools (assert, mock, ...) for testing

https://github.com/quii/learn-go-with-tests - TDD approach to learning Go


## refactoring

`gofmt -r` performs rewriting? https://golang.org/cmd/gofmt/#hdr-Examples


## variadic

Using `...` with slices:

```go
func Max(xs ...int) int {
	…
	for _, x := range xs { … }
	…
}

… = Max(a, b)
… = Max(someSliceOfInts...)
```

Using with `fmt.Println(a ...interface{})` [related SO answer](https://stackoverflow.com/a/27689178):

```go
someStrings := []string{…}
asInterfaces := make([]interface{}, len(someStrings))
for i, s := range someStrings {
	asInterfaces[i] = s
}
fmt.Println(asInterfaces...)
```


## convert string to uint

```go
valueAsUint64, err := strconv.ParseUint(someString, 0, 32)
if err != nil {
	// eg, value too large for 32-bit unsigned integer
	return nil, err
}
valueAsUint = uint(valueAsUint64) // no need to worry about truncation?
```
