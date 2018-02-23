# Fiddler 4

## WCF
to log WCF conversations - add the following to the configuration of the client:

    <system.net>
        <defaultProxy>
            <proxy bypassonlocal="False" usesystemdefault="True" proxyaddress="http://127.0.0.1:8888" />
        </defaultProxy>
    </system.net>
    
## POST editing
In the Tabs on the right, select Filters, Check that Use Filters is checked and scroll down to Breakpoints.

Tick Break request on POST

## Request Editing
Use the composer tab on the right.
Note that you can clone requests that work

## For REST 
use localhost.fiddler as the machine part of the url for port 80

for other ports:
You may need to go to fiddler options and tick "Allow Remote Computers to Connect" then restart fiddler
In Rules/Customize Rules

``` javascript
//in this method
static function OnBeforeRequest(oSession: Session) {
    //add or edit this at the top where the second address is the service port
    if (oSession.host.toLowerCase() == "localhost:8888") oSession.host = "localhost:11625";

    //...
}
```