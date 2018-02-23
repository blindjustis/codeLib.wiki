JQuery Selection

uses css selection pattern so: #id for by id and .class for by class

paths are separated by spaces. e.g. $(‘.tableClass tr’) 
and can be further filtered with the following predicates:

| Selector | 	Result |
| --- | ---- |
| :first |	if the pattern has multiple matches, returns the first match|
| :last |	if the pattern has multiple matches, returns the last match|
| :even |	if the pattern has multiple matches, returns every even ordinal match|
| :odd | 	if the pattern has multiple matches, returns every odd ordinal match|
| :header | is hx e.g. h1 |
| :lt(n) | the first n elements in a selection|
| :eq(n) | element with index n (zero base) |
| :gt(n) | elerments with inex greater than n|
| :focus| focussed element |
| A > B	| the B selector in the path has to be an immediate child of A - selects B|
| A + B | the B selector must be an immediate sibling of A - selects B|
| A ~ B | the B selector must be any sibling of A - selects B|
| [attribute] |	select elements with the required attribute |
| [attribute=value] |	select elements with the required attribute match e.g. a[href=#]|
| :not(A) | does not match A|
| :contains('text') | contains the text 'text' in a text node|
| :empty | no children |
| :parent | all elements with children |
| :has(selector) | contain an element that matches selector | 
| :input | input element |
| :text | text box |
| :password | password box |
| :radio | radio buttons |
| :checkbox | checkboxes |
| :submit | submit button |
| :image | image tags |
| :reset | reset button |
| :button | any \<button\>|
| :file | any file upload button |
| :selected | all selected items in dropdown lists |
| :enabled | |
| :disabled | |
| :checked | |
| :hidden | |
| :visible | |

attribute comparisons can use 

|comparison |op|
| --- | --- |
| != | |
| ^= |begins with|
| $= |ends with|
| *= |contained in|
| *pipecharacter*= equal |to or starts with and followed by a hyphen|
| ~= |comparison to a spce separated list e.g. [class~='active ordered']|

If there are multiple attribute selectors, they must all match for selection