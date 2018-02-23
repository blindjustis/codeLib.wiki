# The Sql Server DateTime (NOT DateTime2) type
Note that although it stores miliseconds, the last digit is rounded to 0,3,7

so .008 rounds down to .007 but .009 rounds up to the next second(!)

## format
type dates in queries as 'YYY-MM-DD'