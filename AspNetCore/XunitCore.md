# Uning xunit with core

reference the following dependencies


typically this:

```json
{
    "Microsoft.NETCore.App": {
      "type": "platform",
      "version": "1.0.1"
    },
    "NETStandard.Library": "1.6.0",
    "xunit": "2.2.0-*",
    "dotnet-test-xunit": "2.2.0-*",
    "xunit.runner.console": "2.2.0-*",
    "xunit.runner.visualstudio": "2.2.0-*",
    "Microsoft.Extensions.Options.ConfigurationExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.DotNet.InternalAbstractions": "1.0.0",
    "Newtonsoft.Json": "9.0.2-*",
    "Moq": "4.6.38-*",
  }
```

  with frameworks set to:

  ```json
  {
    "frameworks": {
        "netcoreapp1.0": {
        "imports": [
            "dotnet5.6",
            "portable-net45+win8"
        ]
        }
    }
  }
  ```


and teh following top level element

```json
{
    "testRunner": "xunit",
}
```

Include the xunit runner configuration if there is one.

```json
{
     "buildOptions": {
        "copyToOutput": {
        "include": [ "xunit.runner.json", "appsettings.json" ]
        }
    }

}
```

If tests have to run non concurrently, add the following xunit assembly attribute in assembly.cs

```csharp
[assembly: CollectionBehavior(CollectionBehavior.CollectionPerAssembly)]
```

To run the tests individually (ex):

```
dotnet test --filter "FullyQualifiedName=FunctionalTests.Users.UsersAdvancedtests.CreateWithPassword"
```