# Activation in IIS

Note that to get the WCF services to activate, the correct features need to be installed in the WebServer Role
on the server.

They are under the Application Development/.Net(version)/WCF

This feature will add a set of handler mappings that map .SVC to the Wcf handlers.
Hence the requirement for .svc in the urls
