# Computational Expressions

look like:

``` fsharp
let builder = Builder ()

builder{
    //computational expression here
}
```
Where Builder is an example of a special class, 
that implements a set of methods
designed to interact with the computational expression.

The computational expression will involve multiple expressions,
and the syntax provides operators that split the expressions
into the current expression and a continuation for he rest of the
operations.

They also alow the injection of behaviour between the completion of
the curent expression and the execution of the completion.

This behaviour is provided by the methods defined for the Builder class.

## Bind and Return

bind has the signature: `Bind ((result : M<'T>) * (continuation : 'T -> M<'T>) ) -> M<'T>`
return has the signature: `Return (t : 'T) -> M<'T>`

I've given the parts of the signature parameter names to make it easier to talk about them.

So, what is all that good for?

Bind is a function that can look at a result and a function that operats on the contents
of that result and can modify the behaviour so that instead of the continuation just executing
it can use M to:
    * decide whether or not to execute continustion or just short circuit
    * modify the result of the continuation in some way
    * possibliy cause some side effect

Return takes a 'T and wraps it as the final M<'T>

## let! and return

Given an instance of class that implements `Bind` and `Return` (called builder in this example), 
you can create computational expressions that utilise them with the operators let! and return:

``` fsharp
let g (a : 'Tin) =
    builder{
        let! x = f a
        return x 
    }
```

where x is of type 'T and f has signature 'Tin -> M<'T>
think about that: x is a 'T not the M<'T> returned by invoking f.

what happens is that let is expaned as follows:
the rest of the computational expression (`return x` in this case)
becomes wrapped up as a continuation function with signature 'T -> M<'T>
and the 'T parameter has the value of x.

More than that, rather than just calling the continuation,
it calls bind with the result of calling f with a and the continuation

so more directly (in a rather verbose style): 

``` fsharp
let g (a: `Tin) =
    let result = f a
    let continuation = builder.return 
    builder.bind (result, continuation)
```
So bind gets passed an M<'t>
it can extract the 'T and pass it as a parameter to the function continuation,
it can use the M to decide whether to execute continuation or return result directly
etc. etc.

The continuation in this case ( return x) just takes the result and wraps it appropriately.
This is required as the continuation needs to return the same type as Bind - because Bind
may short circuit the process and return an M<'T> instead of executing the continuation and
returning that result. The continuation only has a parameter of 'T so it needs to wrap 
the result.

for a two line C.E. this is overkill.
But consider the following example:

``` fsharp
type ProcessResult =
    | Success of string
    | Fail of string

let process1 (input:string)=
    //some transformation returning ProcessResult

let process2 (input:string)=
    //some transformation returning ProcessResult

let process3 (input:string)=
    //some transformation returning ProcessResult
```

where we want to create a function that processes a string using
a pipeline of process1 .. process3

Given a builder class:

``` fsharp
type Pipeline =
    member this.Bind ((result :ProcessResult),  continuation) =
        match result with
        | Success x -> continuation x
        | _ -> result

    member this.Return x = Success x
 ```

 we can write the pipeline as:

 ``` fsharp

let transform s =
    let pipe = Pipeline ()
    pipe {
        let! r1 = Process1 s
        let! r2 = Process2 r1
        let! r3 = Process3 r3
        return r3
    }

 ```

 In this case we know that Return has to result in a Success x
 because it will only execute if the previous expressions resulted in a success.

