Error handling in Sabi framework is a little unique.
Sabi uses `sabi.Err` type instead of Golang standard `error`.
`sabi.Err` takes an any structure type which indicates a reason of an error on creating it.
And `sabi.Err` has some functionalities to make it easier to hold and get error informations.

## Creating an error

The code which creates an Golang standard `error` is as follows.
It is needed for `error` to implement a structure type and its `Error` method, at least.
if there is an error causing the new error, it is needed to implement `Unwrap` method, too.
The amount of these codes are non-negligible, and demotivate to implements a lot of `error`(s) for detailed error handling.

```
(error)
    type FailToDoSomethingError struct { Name string, Amount int }
    func (err FailToDoSomethingError) Error() string { ... }
    err := FailToDoSomethingError{Name:name, Amount:amount　}
```

On the other hand, The code which creates a `sabi.Err` is easier, as follows.
It is only needed for `sabi.Err` to implement a structure type.

```
(sabi.Err)
    type FailToDoSomething struct { Name string, Amount int }
    err := sabi.NewErr(FailToDoSomething{Name:name, Amount:amount})
```

If there is a causing error, the code to create an error becomes as follows:

```
(error)
    type FailToDoSomethingError struct { Name string, Amount int, Cause error }
    func (err FailToDoSomethingError) Error() string { ... }
    func (err FailToDoSomethingError) Unwrap() error { return err.Cause }
    err := FailToDoSomethingError{Name:name, Amount:amount, Cause:cause }
```
```
(sabi.Err)
    type FailToDoSomething struct { Name string, Amount int }
    err := sabi.NewErr(FailToDoSomething{Name:name, Amount:amount}, cause)
```

The code of an error which indicates no error is as follows:

```
(error)
    err := nil
```
```
(sabi.Err)
    err := sabi.Ok()
````

