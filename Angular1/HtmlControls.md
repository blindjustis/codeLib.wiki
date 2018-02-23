#Binding other html controls (other than text)

## forms
forms can be subdivided into areas using `<ng-form name="name for subsection"> ... </ng-form>`

## text areas
text areas behave like text inputs e.g. `<textarea ng-model="ctrl.user.address" required></textarea>`

## check boxes
in addition to using `ng-model` like a text box, you can specify the values for checked and unchecked.
In this example the vales are the strings `'YES'` and `'NO'` note the quotes.
```html
<input type="checkbox"
    ng-model="ctrl.user.agree"
    ng-true-value="'YES'"
    ng-false-value="'NO'">
```

## radio buttons
radio buttons are still grouped by the name attribute.
each item is bound. The whole section can be given a default init
if there is no initial model:

```html
<div ng-init="user = {gender: 'female'}">
    <input type="radio"
        name="gender"
        ng-model="user.gender"
        value="male"> Male

    <input type="radio"
        name="gender"
        ng-model="user.gender"
        value="female"> Female
</div>
```

## lists
Angular can generate the list of options dynamically

```html
<select ng-model="ctrl.selectedCountryId"
    ng-options="c.id as c.label for c in ctrl.countries">
</select>
```

In this case the value would be the id property of th object, the display text the property `label`.

If they are the same the options can be written : `c.label for c in ctrl.countries` here the `label`
would be both the value and the display text.

multiple selected items typically need some indication of how to compare them:
`ng-options="c.label for c in ctrl.countries track by c.id"`

