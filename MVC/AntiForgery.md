# Antiforgery
Anti forgery is about preventing XSS (cross site scripting).

XSS is where a user is tricked into navigating to a
hostile web page while the are logged into a secure site.

Without any XSS protection the hostile page can submit
requests to the secure site, which will have any authentication
cookie submitted automatically.

The MVC approach to XSS is to configure any update request as
follows:

A cookie value is set with a key of:
A related value is also written into a hidden field on the 
legitamite form.

If the values match on submission, then the submission is valid.
A hostile page wont have access to the value it needs to write 
into teh page to create a valid request.

The recieving action (POST) is annotated with the attribute:

``` csharp
[ValidateAntiForgeryToken()] 
```

which will set a precondition on execution of the token match.

The token is created by adding the following code to the view
inside the form.

``` csharp
@Html.AntiForgeryToken()
```

Note that a page with multiple forms can protect the forms
individually: Both the attribute and the token creation method
can take a string parameter that sets the salt used for the
tokens. This value can be different for each form on the page
but must match the value used int the attribute used on
the corresponding action for that form submission.

If you are using claims based security: you must either
assert the claims that the system expects to exist to 
create the token from, or tell it to use a differnt claim.

To set your own:

``` csharp
    //at the end of Application_start in Global.asax
    //call the static method:
    AntiForgeryConfig.UniqueClaimTypeIdentifier = "Your claim name, unique to user";
```

Or make sure you create the required claims:

``` csharp
List<Claim> _claims = new List<Claim>();
_claims.AddRange(new List<Claim>
{
    new Claim("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier", value)),
    new Claim("http://schemas.microsoft.com/accesscontrolservice/2010/07/claims/identityprovider", value)
});
// where value is something unique per user

```
