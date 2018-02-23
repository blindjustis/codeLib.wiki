# SimpleMde

[SimpleMde](https://simplemde.com/)

Is a library providing a markdown editor that is built on a text area.

```html
<div class="form-group">
    @Html.CustomTextAreaFor(m => m.Data.MdContent, new { @class = "form-control"})
 </div>
```

In this example, a custom button has been added to the toolbar to create image links from a selection from an ajax lookup:

```javascript
var simplemde;
  $(document).ready(
        function() {
            simplemde = new SimpleMDE(
                {
                    element: document.getElementById("Data_MdContent"),
                    toolbar: [
                        "bold", "italic", "heading", "|",
                        "quote", "unordered-list", "ordered-list", "|",
                        "link",
                        {
                            name: "generalPic",
                            action: function (editor) {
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
                                                // note editor capture
                                                //fetch the result of the looup or pass the following as a completion callback
                                                var pos = editor.codemirror.getCursor();
                                                editor.codemirror.setSelection(pos, pos);
                                                editor.codemirror.replaceSelection("image-url");
                                                dialog.close();
                                            }
                                        }
                                    ]
                                });


                            },
                            className: "fa fa-picture-o",
                            title: "Uploaded Picture",
                        },
 
                        "|",
                        "preview", "side-by-side", "fullscreen", "|",
                        "guide"
                    ]
                });

        });

```

the simple named items `"bold", "italic", "heading"` etc. are the standard buttons that are displayed.
`"|"` is a separator.

the object named `generalPic` is a custom button
