#Implicit Flow

In the implicit flow, the "Client Application" never sees the Resource Owners credentials.

Typically:

 * Client app redirects Resource Owners browser to authorisation point, with client id and return address etc in the query string.
 * Authorisation point displays the logon screen in the browser.
 * When the user authenticates, they may be shown a screen explicitly asking the to grant access to the client app.
 * The Authentication point redirects the browser to the return url for the client app, with the access token on the query string.
 * The Client App can now access the resource with the provided bearer token.

 