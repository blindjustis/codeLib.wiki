# Uploading files over Ajax by Javascript

So in this example, a file is uploaded along with a caption and gets a json object back with the server filename and caption returned.

It matches the streaming example in the Web API article on file uploads.

It also presents a progress bar for the upload.

```css
#progress-wrp {
    border: 1px solid #0099CC;
    padding: 1px;
    position: relative;
    height: 30px;
    border-radius: 3px;
    margin: 10px;
    text-align: left;
    background: #fff;
    box-shadow: inset 1px 3px 6px rgba(0, 0, 0, 0.12);
}

    #progress-wrp .progress-bar {
        height: 100%;
        border-radius: 3px;
        background-color: #f39ac7;
        width: 0;
        box-shadow: inset 1px 1px 10px rgba(0, 0, 0, 0.11);
    }

    #progress-wrp .status {
        top: 3px;
        left: 50%;
        position: absolute;
        display: inline-block;
        color: #000000;
    }
```

```html
<h2>Upload File</h2>
<form>
    <div><label for="caption">Caption</label><input type="text" id="caption" /></div>
    <div><input type="file" name="pic" id="pic" /></div>
</form>

<div id="progress-wrp">
    <div class="progress-bar"></div>
    <div class="status">0%</div>
</div>

    <script src="~/Scripts/Upload.js" type="text/javascript"> </script>
    <script type="text/javascript">
        $(
            $("#pic").on("change",
                function(e) {
                    var file = $(this)[0].files[0];
                    var cap = $('#caption').val();
                    var upload = new Upload(cap, file);

                    // maybe check size or type here with upload.getSize() and upload.getType()

                    // execute upload
                    upload.doUpload('@Model.Url', function (data) { alert(data.Caption)});
                })
        );
    </script>

```

url should probably be in the constructor.
file and caption parameters to the upload method and ditch teh other props

(i.e. typical usage is multiple file uploads to the same service, rather than a file uploded to multiple services...)

Also the call back in success/fail could be either at constructor or upload method call.

```javascript
<script type="text/javascript">

    var Upload = function (caption, file) {
        this.file = file;
        this.caption = caption;
    };

    Upload.prototype.getType = function () {
        return this.file.type;
    };
    Upload.prototype.getSize = function () {
        return this.file.size;
    };
    Upload.prototype.getName = function () {
        return this.file.name;
    };
    Upload.prototype.doUpload = function (url) {
        var that = this;
        var formData = new FormData();

        // add assoc key values, this will be posts values
        formData.append("caption", this.caption);
        formData.append("file", this.file, this.getName());
        formData.append("upload_file", true);

        $.ajax({
            type: "POST",
            url: url,
            xhr: function () {
                var myXhr = $.ajaxSettings.xhr();
                if (myXhr.upload) {
                    myXhr.upload.addEventListener('progress', that.progressHandling, false);
                }
                return myXhr;
            },
            success: function (data) {
                // your callback here
            },
            error: function (error) {
                // handle error
            },
            async: true,
            data: formData,
            cache: false,
            contentType: false,
            processData: false,
            timeout: 60000
        });
    };

    Upload.prototype.progressHandling = function (event) {
        var percent = 0;
        var position = event.loaded || event.position;
        var total = event.total;
        var progress_bar_id = "#progress-wrp";
        if (event.lengthComputable) {
            percent = Math.ceil(position / total * 100);
        }
        // update progressbars classes so it fits your code
        $(progress_bar_id + " .progress-bar").css("width", +percent + "%");
        $(progress_bar_id + " .status").text(percent + "%");
};
```