# The Bootstrap Dialog library

[BootstrapDialog](https://nakupanda.github.io/bootstrap3-dialog/)

Instead of writing out the html for a Bootstrap dialog component, it provides functions for making simple dialogs easy.

Ex:

```javascript
BootstrapDialog.show({
    title: 'Uploaded Pictures',
    message: '<h1>Write your example here.</h1> <input type="Text" />',
    buttons: [
        {
            label: 'Close',
            action: function(dialog) {
                dialog.close();
            }
        },
        {
            label: 'Insert',
            action: function(dialog) {
                foo();
                dialog.close();
            }
        }
    ]
});
```

In this simple example it has the title: 'Uploaded Pictures'
the main body content: '<h1>Write your example here.</h1> <input type="Text" />',
one button that closes teh dialog.
and one that executes the function foo(); before closing the dialog.

A more complex example with a form in the body:

```javascript
BootstrapDialog.show({
    title: 'Upload a Picture',
    message: '<div id="progress-wrp"><div class="progress-bar"></div><div class="status">0%</div></div><form><input type="file" name ="pic" id="pic"/></form>',
    buttons: [
        {
            label: 'Close',
            action: function (dialog) {

                dialog.close();
            }
        }
    ],
    onshown: function (dialogRef) {
        $("#pic").on("change",
            function(e) {
                var file = $(this)[0].files[0];
                var upload = new Upload(file);

                // maby check size or type here with upload.getSize() and upload.getType()

                // execute upload
                upload.doUpload('/api/Pictures/PostFormData');
            });
    }
});
```

note that the event handler is tied up in onshown to the `change` method on the `pic` control.