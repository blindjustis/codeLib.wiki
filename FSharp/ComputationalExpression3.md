# Combine

What if you want to implement proper yield semantics?

i.e. the expression yields multiple values:

``` fsharp
builder{
    yield 1
    yield 2
}
```

This requires the help of more methods implemented by the builder.
`yield` does not result in an early return from the expression,

For this to work the two results in the example need to be combined into one result.

This is done by the `this.Combine` method.

If the wrapper type is option in the example we could combine them like this:
//in this example we combine the two numbers by adding them.

``` fsharp
 member this.Combine (a,b) = 
        match a,b with
        | Some a', Some b' ->
            printfn "combining %A and %A" a' b' 
            Some (a' + b')
        | Some a', None ->
            printfn "combining %A with None" a' 
            Some a'
        | None, Some b' ->
            printfn "combining None with %A" b' 
            Some b'
        | None, None ->
            printfn "combining None with None"
            None
```
Combine takes two wrapped values and creates a single wrapped result from them.

This isn't enough however.

you must also implement Delay. 
Delay says how a section of the computational expression should be executed. 
(Taking a section to be a sequence that ends in some form of return, yield or implicit zero)

``` fsharp
    member this.Delay(f) = 
        printfn "Delay"
        f()
```

To execute an expression like:
``` fsharp
builder {
    printfn "Hello"
}
```

would requiredthe builder to implement Zero, and implementing Delay would mean that the 
execution would run Delay to run the section. (Delay would be presented with the a function
like  `let fn () = printfn "hello"; builder.Zero()` )

So what is actually happening?

the two yields in the sequence are separate, the second one is not a continuation of the other.
note that Combine will be applied pairwise down the expression so:

``` fsharp
builder{
    yield 1
    yield 2
    yield 3
}
```

would return Some 6, the same would happen if the yields were replaced with returns.


``` fsharp
builder{
    yield 1
    let! x = None
    yield 3
}
```

would result in Some 1 ( because the Bind at the let! would not execute the completion 
containing the yield 3)

Note that each of these sections is executed by Delay. A default computational expression can cope with
one section and automatically just executes the section. However, if you implement Delay in the builder 
it will be used to execute even a single section.

Combine executes as soon as the  results become available e.g.

``` fsharp 
builder { 
    yield 1
    yield 2
    }
```

Would result in a Delay wrapping the execution of the whole workflow, 
and an inner delay executing the second `Yield`

Combine would apply to the result of the inner delay.

    outer Delay
        Yield an unwrapped 1 as an option
        inner Delay
            Yield an unwrapped 2 as an option
        inner Delay Done
        combine 1 and 2
    outer Delay Done

Delay returns the result of the sequence, so could be used to modify the result....

## Ordering

as the execution order is item1, the rest as a completion
                            item 2, the rest after item 2 as a completion

etc. the combines happen from the inside out, ie item 1 combines with the result of the 
completion, whci was created from combining results *inside* the completion and so on.