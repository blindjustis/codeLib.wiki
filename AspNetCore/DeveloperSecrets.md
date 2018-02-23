# Developer Secrets

NOTE these are not kept securly. They are simply not in the same tree so not checked into version control.

The secret manager is installed by adding a package to the tools section of project.json:

``` json
"tools": {
  "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
  "Microsoft.Extensions.SecretManager.Tools": "1.0.0-preview2-final"
},
```
to install type `dotnet restore` in the project root.

the commands to work with secrets depend on a value being set in project.json:

``` json 
{
    "userSecretsId": "aspnet-WebApp1-c23d27a4-eb88-4b18-9b77-2a93f3b15119",

    "dependencies": { 
        "Microsoft.Extensions.Configuration.UserSecrets": "1.0.0-rc2-final"
    }
}
```

The value can be anything, but is typically unique to the project.

You can now create settings with `dotnet user-secrets set Key Value` from the project tool folder.
(you can use another directory by adding `--project <<myProjectPathWithDrive>>`)

To access the setting in code, first setup the system in Startup:

``` csharp
public Startup(IHostingEnvironment env)
{
    var builder = new ConfigurationBuilder()
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
        .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true);

    if (env.IsDevelopment())
    {
        builder.AddUserSecrets();
    }

    builder.AddEnvironmentVariables();
    Configuration = builder.Build();
}
```

Note this is only valid for development.

`dotnet user-secrets -h` will display command help.