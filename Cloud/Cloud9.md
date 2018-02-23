# Cloud 9 https://c9.io

Note workspace names are lower case!

Note you can only paste into the environment with ctrl+V - not by menu

`lsb_release -a` in a terminal will tell you the version of Ubuntu installed

## setup for .net core - 1.1
in the command window do `sudo apt-get update`

on complete `sudo apt-get install apt-transport-https`

You can now complete the normal .net core install => see ms site.

do a `npm install -g npm`
`echo "export NODE_PATH=$NODE_PATH:/home/ubuntu/.nvm/versions/node/v4.6.1/lib/node_modules" >> ~/.bashrc && source ~/.bashrc`
`export NODE_PATH=$NODE_PATH:/home/ubuntu/.nvm/versions/node/v4.6.1/lib/node_modules`

typically you will want to npm install -g yo bower grunt-cli gulp-cli

When you want to run an asp.net app from the workspace for testing:

you need to use port 8080

```csharp
```

and the external url is:

workspace-username.c9users.io

e.g. webshopcode-blindjustis.c9users.io

NOTE the workspace is the environment no the project name intheat environment.