# Matching

The Matching syntax is

    match var with
    | pattern1 -> outcome1
    | pattern2 -> outcome2

if var matches pattern1 then it executes outcome 1.
it is a kind of case statement.

`_` matches any pattern, but note that the compiler cheks to make sure there is a 
pattern for every possible value of var given it's type. The wild card `_` obviously
won't provide that information.

Patterns can extract parts of var as variables:

    match var with
    | ( 3, y) -> some function of y
    | ( _, z) -> some function of z

"fall through" cases are possible, so long as the patterns are compatible
(i.e. provide all the required arguments for the outcome:

    match var with 
    | pattern1a | pattern1b -> outcome1
    | pattern2 -> outcome 2

it can be extended to perform further checks:

   match var with
    | pattern1 when boolTest1 -> outcome1
    | pattern2 when boolTest2 -> outcome2

i.e. var would have to match pattern1 and return true from boolTest1
for outcome1 to be executed.

Note that if you are using the pattern :? someType 
to see if var is of type someVar, you will often have to explicitly
box var e.g.

    let isInt v =
        match box v with
        | :? int -> printf "Is int\n"
        | _ -> printf "Something Elese!\n"
        
    isInt "Hello"
    isInt 3

Patterns depend on the type being matched.