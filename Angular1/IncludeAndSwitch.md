# Include and Switch
Angular web pages can be factored into smaller components without custom directives in simpler
cases with the `ng-include` and `ng-switch` angular directives.

## ng-include

```html
<div ng-include="expr"></div>
```

the name of the included file `expr` is a javascript expression, e.g. `ctrl.templateName` so
when the name of the template is a constant it **must be expressed in quotes** to indicate a 
string literal.

The telmplate is a remote html fragment that will be included in the resulting text.

It can use any local variables that are in scope, e.g. the current value in an `ng-repeat`.

As these dependencies are not exteralised, they should be simple, and constrain the context
in which the template fragment can be used.

**Note** that this can only be operational when the pages are served by a webserver.
as the fragments are recieved by ajax.

## ng-switch
`ng-switch` allows a template fragment to depend on the result of an expression.

```html
<div ng-switch="expr">
    <div ng-switch-when="value1">
    content1
    </div>
    <div ng-switch-when="value2">
    content2
    </div>
    <div ng-switch-default>
    default content
    </div>
</div>
```
In this case, `expr` is a javascript expression. The when clauses are simple vaules. ("value1", "value2" etc.).
In this case the content is inline, but `ng-include` could be used to externalise the fragment.
