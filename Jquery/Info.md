# JQuery Info Methods
| Action| 	Effect|
| --- | --- |
| length() 	|Number of elements returned by the selector|
| width() 	|width of an element no margin, border, padding|
| height() 	|height of an element no margin, border, padding|
| position().left 	|x position of an element|
| position().top 	|-y position of an element|
| is(selector) | check the current selection matches a condition |
|  val() | get the value of first item in a selection or apdate all of them|
| isNumeric() | is a rep of a number (includes string e.e. '1')|

width and height have inner, outer and a version of outer taking true as an argument
e.e. outerWidth(true) that measure including padding, padding + border, padding + border + margins

results are in pixels.