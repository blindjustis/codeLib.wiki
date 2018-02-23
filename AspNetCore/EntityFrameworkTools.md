#Entity Framework Tools

## Migrations
The tools for core entity framework run from the normal command line.

Add a migration to a project by running the following command in the project's directory:

`dotnet ef Migrations Add <migrationName> -c <context name>`

Generate a script with :

Usage: dotnet ef migrations script [arguments] [options]

Arguments:
  [from]  The starting migration. If omitted, '0' (the initial database) is used
  [to]    The ending migration. If omitted, the last migration is used

Options:
  -o|--output <file>              The file to write the script to instead of stdout
  -i|--idempotent                 Generates an idempotent script that can used on a database at any migration
  -c|--context <context>          The DbContext to use. If omitted, the default DbContext is used
  -e|--environment <environment>  The environment to use. If omitted, "Development" is used.
  -h|--help                       Show help information
  -v|--verbose                    Enable verbose output

  ##NOTE
  Migrations are not supported for class libraries at the moment.
  Convert your class library as follows

Add the following to the project.json

  ```json

{
    "buildOptions": {
        "emitEntryPoint": true
    },
    "dependencies": {
        "Microsoft.EntityFrameworkCore.Tools": {
            "version": "1.0.0-preview2-final",
            "type": "build"
        }
    },
    "tools": {
        "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final"
    },

    "frameworks": {
        "netcoreapp1.0": {
            "dependencies": {
                "Microsoft.NETCore.App": {
                    "type": "platform",
                    "version": "1.0.0-*"
                }
            }
        }
    }
}

And add a program.cs

``` csharp
    public class Program
    {
        public static void Main(string[] args)
        {
            //this do nothing is for ef migrations (!)
        }
    }

```

