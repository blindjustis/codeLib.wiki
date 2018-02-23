# More computational expressions

One important feature to understand, is that a computational
expression that manipulates a type M<'T> is expected to return an M<T>

## Zero
If the expression does not explicity return an M<'T> either
by return or return!, the method Zero is requied in the builder.

`member this.Zero () = //return he default M<'T> e.g. Success or M<unit>`

The result represents the outcome of a successful execution of a
computational expression that  has no return value.

Zero only exists if it makes sense for a CE to have no real return value
for example seq does not, but async does (typically it does side effect things)

## do!
So in normal f# `do` can often be dropped.
It represents calling a function that has no useful return value (i.e. unit)
I.e.something with a side effect.

Like `let!`, `do!` resolves into a call to `Bind` on the builder.

Since `do!` is an excamation mark version, the expression 'done' must
return M<'T> where 'T is typically Unit.

``` fsharp
builder{
    do! exp1()
    do! exp2()
}
```

If the wrapper is Option
and exp1 were to return None
then the binder may be configured so that exp2 does not execute

Note that a succesful execution of this workflow will invoke Zero on builder.

## yield!
yield requires the implementation of the methods this.Yield and/or this.YieldFrom

They behave exactly like this.Return and this.ReturnFrom

Typically a builder will implement either return or yield depending on the intended
semantics : use yield for enumeration sematics. ex. seq.