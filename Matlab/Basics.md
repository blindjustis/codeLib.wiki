# Matlab basics

note that matlab is case sensitive, and built in functions are lower case
strings and single characters are the same type and in single quotes.
logical results are bit i.e. 0,1 and are evaluated left to right
so 1 < x < 2 is allways true ( 1 < x => 0,1 which is < 2)
trig functions are in radians, degree versions are sind etc.
to find the nth root of a number, the function is nthroot e.g. nthroot(8,3) == 2
just dont use \ e.g. 3\12 which divides 12 by 3(!)

columns are described as row x column

clear	ditch variables
clc		clear the screen
pi		3.1415...

a scalar value in matlab is a 1x1 array
[] is an empty matrix
x = [7 9] or x = [7,9] is a row array
x = [7;9] is a column array
x = 1:3 is the same as [1 2 3]
x = 1:0.5:3 is the same as [1 1.5 2 2.5 3] //the step can be -ve e.g. 9:-2:2 => [9, 7 , 5, 3 , 1]
linspace( start, end, numberOfElements) generates arrays with `numberOfElements` values from start to end
logspace will distribute the elements log10 e.g. for a log plot axis where `start` and `end` are the expponents of 10
e.g logspace(2,4,3) => [10^2, 10^3, 10^4] 
y = x'	y is the transpose of x
rand(n) generates an nxn matrix of random numbers
rand(row,col) genrates a rowxcol matrix of random numbers
zeros is like rand but for 0 matrices
ones is for 1 matrices

vectors can be concatenated: e.g. 2 1x2 row vectors a and b, can be concatenated into
a 1 x 4 vertor with [a b] or a 2x2 with [a;b] etc.
a vector can be built a row or column at a time from a [ by adding an element as at a time]
assigning [] to an element in a vector will delete that element

```matlab
v = [1 2 3]
v[1] = []
```

v is now [1 3]

With matrices [] can be assigned to a row or a column to remove the row or column.
mat(:, 2) = [] would remove column 2

note that rand creates values on the (0,1) open interval (i.e. never 0 or 1)

To generate integers on a range use randi([min,max],[m,n])
generates numbers in the closed range min -> max filling an m x n matrix.
randi([min,max]) will create a 1 x 1 result
randi(max) will create a result on the range 1 -> max 

save filename var	saves the variable var to a file names filename
load filename restores the variable saved in the file with the original variable name

in the ui in the workspace window, you can click on a file and import it (e.g as a matrix variable)

values in matrices are indexed with () brackets e.g.x(1,2)
instead of a number use end to indicate the last row or column
you can index from end e.g. end-3
use : in place of a number to select all the values to select a colum or row x(:,1) is col 1
x(:,end-2:end) would be the last 3 columns

Data can be extracted from an array can use multiple indexes to create a new matrix.
in such a case the index in the () is a set of vectors

e.g. z([1,2],[1,2]) would be the 2x2 square matrix from z(1,1) -> z(2,2)

ranges can be used, eg for some matrix mat mat(1:2,2:3) would result in a 2x2 matrix
from rows 1 and 2, columns 2 and 3

to get (say) all the columns for 2 rows ex: mat(2:3, :)
whold have all the columns from rows 2 and 3 so a 2x? matrix

using a single index into a 2d matrix counts from 1,1 column by column.

Note that entire rows/columns can be assigned e.g. mat(1,:) = 5:9
if mat has 5 columns, row 1 will have the values replaced.

you can assign a matching matrix, or a single value too.
e.g.  mat(1,:) = 12 would set all columns on row 1 to 12

note mat(1:2, 4) = [1 1]' (for example) on an originally 2x3 matrix would add a 4th column.

## NOTE indexes start at 1

array + scalar adds the scalar to every element in the array
array + array of same rank buils the array which is the element wise sum

max(array) selects the max value from the array - i.e. all functions expect array args

``` matlab
A*B does proper matrix multiplication
A .* B will do element by element [1 2] .* [3 4] => [3 8]
```

size(A) gets the dimensions of the matrix A
(length(a) will get the max(rows, columns) ! so really only useful for vectors)
(numel(A) will count all the elements)

note you can assign multiple elements at once: [a,b] = size(mat)
so if mat is a 2x3 matrix a == 2, b== 3

multiple assignment [r,c] = size(A) will set r to rows, c to columns
with 2 outputs, max on an array returns the value and the index(!)

randi([min,max],rows,cols) prodices a rows x cols matrix of random nos from min to max

##Other matrix functions

reshape     trim a matrix
fliplr      exchange left for right
flipud      exchange top for bottom
rot90       rotate elements 90degrees (or multiples)
repmat      create a bigger matrix by repeating a smaller one
repelem     expand each element into an mxn matrix 

## Plots
plot( arrayX, arrayY) draws a quick graph
if you issue a hold on command, multiple calls to plot will overlay. You can control the presentation of the data via a 3rd argument : a string of the format 'colourlinesymbol'
'r-*' displays a line joining points, in red with * for the points. k is black. no - is no line
close all will close the graph window.
plot(arrayY) will use the values 1 to n for the x axis
plots can be annotated with title(str) to add a title and xlabel(str) and ylabel(str)
legend(str1, str2...) will add a legend for each variable plotted on y

there is an fft(array) function

> < etc can be applied either to scalars, a scalar and an array or 2 arrays of same rank, result is an array.n(1x1 in the case of scalars. 1 is true, 0 is false

logical operations can be combined with & and | (even array operations)

Logical operations can be used to select values from an array.
so give boolArray = numArray < 4, res = numArray2(boolArray) if boolArray and numArray2 are of the same order selects all the values from numArray2 where boolArray is 1

you can also update an array inplace numArray(numArray > 5) = 10 would replace 5 with 10 in numArray

constructs
if test
[else]
end

for var in a:b
end

## 3d matrixes
easiest creation, create the layers as 2d matrices and concatenate them
var3d = []
var3d(:,:,1) = layer1
var3d(:,:,2) = layer2

layer1 and layer2 must be the same order say a x b

var3d will now be a x b x 2

## functions
most functions will oerate on matrixes returning a matrix of the same order of results e.g. abs(A) would apply abs to each element.

min and max will operate on a matrix and select a scalar that is the appropriate value
sum will add all the elements, prod will multiply them all together

diff applies to a vector and returns a vector of the differences between elements diff([1 2 3]) results in [1 1]
diff([3 2 1]) results in [-1 -1]
