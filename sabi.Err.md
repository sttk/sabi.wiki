Error handling in Sabi framework is a little unique.
Sabi uses `sabi.Err` type instead of Golang standard `error`.
`sabi.Err` takes an any structure type which indicates a reason of an error on creating it.
And `sabi.Err` has some functionalities to make it easier to hold and get error informations.

The code which makes an `error` is as follows.
It is needed for `error` to implement a structure type and its `Error` method, at least.
if there is an error causing the new error, it is needed to implement `Unwrap` method, too.
The amount of these codes are non-negligible and demotivate to implements a lot of `error`(s) for detailed error processing.

```
    type FailToDoSomethingError struct {}
    func (e FailToDoSomethingError) Error() string { ... }
    err := FailToDoSomethingError{}
```

On the other hand, The code which makes a `sabi.Err` is easier, as follows.
It is only needed for `sabi.Err` to implement a structure type.

```
    type FailToDoSomething struct {}
    err := sabi.NewErr(FailToDoSomething{})

```
