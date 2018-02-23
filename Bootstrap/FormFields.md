# Laying out a form with Bootstrap

form needs the class form-horizontal

row needs wrapped in a div with class form-group

control needs wrapped in a div with class to sort out colum on grid

    @using (Html.BeginForm("Add", "ManageProduct", new { Area = "CatalogueManagement", id = "" }, FormMethod.Post, new { @class = "form-horizontal", role = "form", enctype = "multipart/form-data" }))
    {

        <div class="form-group">
            @Html.LabelFor(m => m.MarkdownText.Value, new { @class = "control-label col-xs-2" })
            <div class="col-xs-10">
                @Html.CustomTextAreaFor(m => m.MarkdownText.Value, new { @class = "form-control" })
                @Html.ValidationMessageFor(m => m.MarkdownText.Value, null, new { @class = "text-danger" })
            </div>
        </div>
    }

Note teh custom Html helpers are used

This can be gerenated with the helper method `TextBoxGroupFor` which will set the class as `control-label col-md-2` for the label,
and col-md-10 for the div containing the control.