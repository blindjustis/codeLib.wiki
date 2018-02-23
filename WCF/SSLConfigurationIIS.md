# Configuring SSL with IIS for WCF

Use transport security instead of message.

Certificate needs to match server name.
Server website needs to have ssl in the bindings, with the correct certificate bound.
IIS Application needs to be set for SSL required, accept client credentials.