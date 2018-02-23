# Cloaking while angular bootstraps

uses the following css in the angular script.
Because it wont load till the script has loaded, it can be beneficial to
add the style to the applications css too.

```css
[ng\:cloak], [ng-cloak], [data-ng-cloak], [x-ng-cloak],.ng-cloak, .x-ng-cloak {
    display: none !important;
}
```

The add the class ng-cloak to any elements that must be hidden until angular has booted.

The directives `ng-hide` and `ng-show` can be bound to bool ctrl properties.