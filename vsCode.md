# Visual Studio Code 

## load web pages in browser

**important** open work as a folder.
open te control pallette shift + ctrl + p
choose `Configure Task Runner` and replace the default text with:

```json
    {  
        "version": "0.1.0",  
        "command": "chrome",  
        "windows": {  
            "command": "C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe"  
        },  
        "args": ["${file}"]  
    }  
```

now ctrl + shift + b will open the current file in chrome.

## settings
guides
    "editor.renderIndentGuides" = true

Hide tabs
    "workbench.editor.showTabs" = false


## Keys
ctrl+shift+v        toggle between markdown and preview
ctrl+k v            open side by side markdown preview

## installed extensions
example (my current list)

    C:\Program Files (x86)\Microsoft Visual Studio 14.0>code --list-extensions
    adamhartford.vscode-base64
    bradygaster.azuretoolsforvscode
    donjayamanne.githistory
    donjayamanne.python
    DotJoshJohnson.xml
    humao.rest-client
    Ionide.Ionide-FAKE
    Ionide.Ionide-fsharp
    Ionide.Ionide-Paket
    jakethashi.vscode-angular2-emmet
    jchannon.csharpextensions
    mohsen1.prettify-json
    ms-mssql.mssql
    ms-vscode.csharp
    msazurermtools.azurerm-vscode-tools
    nwallace.createGUID
    PeterJausovec.vscode-docker
    samverschueren.yo
    slevesque.vscode-hexdump

    ianhoney.task-master
    ms-vscode.mono-debug

### hexdump
make sure the file is saved that you want to hexdump

### rest-client
filetype must be http.
you can separate multiple requests in the one file with three hashes `###` AFTER a blank line
you should see an execute link option above the verb if everything is right.

e.g.

```http
GET /some-url HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IkYwQTc0MzdDQjRGRjhEQTg3Q0NBQjgxRjdGQTRDMjkwOEJGRTU2QzIiLCJ0eXAiOiJKV1QiLCJ4NXQiOiI4S2REZkxUX2phaDh5cmdmZjZUQ2tJdi1Wc0kifQ.eyJuYmYiOjE0ODY2NTYwNDcsImV4cCI6MTQ4NjY1OTY0NywiaXNzIjoiaHR0cHM6Ly93dG9waXNwaWxvdC5henVyZXdlYnNpdGVzLm5ldCIsImF1ZCI6Imh0dHBzOi8vd3RvcGlzcGlsb3QuYXp1cmV3ZWJzaXRlcy5uZXQvcmVzb3VyY2VzIiwiY2xpZW50X2lkIjoiVzJQSU9TIiwic3ViIjoiYm9iQGNvbnRvc28uY29tIiwiYXV0aF90aW1lIjoxNDg2NjU2MDQ3LCJpZHAiOiJsb2NhbCIsInNjb3BlIjpbIm9mZmxpbmVfYWNjZXNzIiwib3BlbmlkIiwicHJvZmlsZSIsIncycCJdLCJhbXIiOlsicGFzc3dvcmQiXX0.htiYJZYfLHu-z8qcMu9ZAzYPJHOj4Q0aLJB-vhg1YostwxAkFfMnQP0u9Rckl0M52620POdI-72psYJhK0Rx4cpM8Nj_1qtA0z-tOTNMdHPMZ-KVNOsm5ZjXELOcsGS_03BWohOJhK5Qb-34Llz2KX5fivJB5eRWfgVdGc6sgToYg5ffKWBz0Ll-_qrlOyuyV_Gyu2dBBqPvNlAWOVNA0WPjwItixJeeU1ifCbcSOJruho6YXkjfwP1hhwaW6KCc4y3Hi4r7lRQiXIDBMG9hZS3vTYaxG8C4QGPp3Dk853rQeZSEFkgSyW5k9EKIgmbEF1J1K5hDkHZN1JV7j4Lv_g
Accept: application/json
Content-Type: application/json

###

POST /some-other-url HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IkYwQTc0MzdDQjRGRjhEQTg3Q0NBQjgxRjdGQTRDMjkwOEJGRTU2QzIiLCJ0eXAiOiJKV1QiLCJ4NXQiOiI4S2REZkxUX2phaDh5cmdmZjZUQ2tJdi1Wc0kifQ.eyJuYmYiOjE0ODY2NTYwNDcsImV4cCI6MTQ4NjY1OTY0NywiaXNzIjoiaHR0cHM6Ly93dG9waXNwaWxvdC5henVyZXdlYnNpdGVzLm5ldCIsImF1ZCI6Imh0dHBzOi8vd3RvcGlzcGlsb3QuYXp1cmV3ZWJzaXRlcy5uZXQvcmVzb3VyY2VzIiwiY2xpZW50X2lkIjoiVzJQSU9TIiwic3ViIjoiYm9iQGNvbnRvc28uY29tIiwiYXV0aF90aW1lIjoxNDg2NjU2MDQ3LCJpZHAiOiJsb2NhbCIsInNjb3BlIjpbIm9mZmxpbmVfYWNjZXNzIiwib3BlbmlkIiwicHJvZmlsZSIsIncycCJdLCJhbXIiOlsicGFzc3dvcmQiXX0.htiYJZYfLHu-z8qcMu9ZAzYPJHOj4Q0aLJB-vhg1YostwxAkFfMnQP0u9Rckl0M52620POdI-72psYJhK0Rx4cpM8Nj_1qtA0z-tOTNMdHPMZ-KVNOsm5ZjXELOcsGS_03BWohOJhK5Qb-34Llz2KX5fivJB5eRWfgVdGc6sgToYg5ffKWBz0Ll-_qrlOyuyV_Gyu2dBBqPvNlAWOVNA0WPjwItixJeeU1ifCbcSOJruho6YXkjfwP1hhwaW6KCc4y3Hi4r7lRQiXIDBMG9hZS3vTYaxG8C4QGPp3Dk853rQeZSEFkgSyW5k9EKIgmbEF1J1K5hDkHZN1JV7j4Lv_g
Accept: application/json
Content-Type: application/json

{
    "prop" : "value"
}

###
```

### mssql
see the commands sql: connect
and sql disconnect

filetype needs to be sql

The connect command will be saved as an option for selection on the next uses


## xml

^ Shift P `XML Tools` supports xpath query, display as tree