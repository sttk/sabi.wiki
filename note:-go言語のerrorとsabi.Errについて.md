> This page is my personal note and written in Japanese.

sabiではエラーを定義するために`sabi.Err`構造体を用意している。

go言語の標準的なエラー定義では、`error`インターフェイスを満たすようにエラーを表現する構造体が定義される。
`error`インターフェイスを満たすためには`Error()`メソッドを定義する必要があり、さらに先に発生したエラーを保持(Wrap)してそれを利用したい場合には、構造体に`error`型のフィールドを用意して設定し、そのエラーを返す`Unwrap`メソッドを定義する必要がある。

```
type DataNotFoundError struct {
  Info1 string  // エラーが発生した時の状況を知るための、とある情報1
  Info2 int     // エラーが発生した時の状況を知るための、とある情報2
  cause error   // 先に発生したエラーをWrap
}

func (e DataNotFoundError) Error() string {
  return fmt.Sprintf("MyError: Info1=%s, Info2=%d, cause=%s", e.Info1, e.Info2, e.cause.Error()) }

func (e DataNotFoundError) Unwrap() error {
  return e.cause
}

func main() {
    cause := ...
    err := DataNotFoundError{Info1:"情報1", Info2:2, cause: cause}
    ...
}
```

このように、1つのエラーを定義するためにちょっとした量の実装を必要とする。
さらに`Error()`がエラーの特定に不十分な場合は、`errors.Is(e1, e2)`のために`Is()`メソッドを用意するとか、`errors.As(e1, e2)`のために`As()`メソッドを用意するとか、さらなる実装が必要とされることもある。

プログラムの中で発生するエラーには様々なものがあり、どういった種類のエラーが発生したかを特定するための情報がエラー構造体に含まれていなければならない。
それをエラー構造体のフィールドに文字列やコード番号など用意して保持させる方法も考えられるが、それではそのフィールドに設定する値の一意性を確保し、識別を可能にするための規約や工夫が必要になってしまう。

`sabi.Err`を使用すると、エラーの理由を示す構造体を定義するだけで済むようになる。

```
type DataNotFound struct {
  Info1 string
  Info2 int
}

func main() {
    cause := ...
    err := sabi.NewErr(DataNotFound{Info1:"情報1", Info2:2}, cause)
    ...
}
```

さらに`error`構造体をエラーの理由を示す構造体として使用することもできる。

```
func main() {
    cause := ...
    err0 := DataNotFoundError{Info1:"情報1", Info2:2, cause: cause}
    err := sabi.NewErr(err0, err0.Unwrap()) }
```
