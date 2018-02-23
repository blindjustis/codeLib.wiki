# Command Line Args

The standard library for dealing with command line args is `Microsoft.Extensions.CommandLineUtils`

It is designed for creating the kind of apps that execute as `exeapp command arguments options`

where `command` indicates teh operation to carry out
`arguments` is a list of values without flags
`options` have flags e.g. `-t` , `--value=12` or whatever.

```csharp
       static void Main(string[] args)
        {
            var request = new CommandLineApplication(false);

            //add a command
            request.Command("send", req =>
            {
                CommandOption accounts = req.Option("-a | --accounts", "Regenerate Account Audit Data.", CommandOptionType.NoValue);

                CommandOption configKey = req.Option("-k | --configKey <key>", "Key in appsettings for connection strings etc.", CommandOptionType.SingleValue);
                var cmds = req.Argument("filePath", "File(s) to load.", multipleValues: true);

                req.HelpOption("-? | -h | --help"); //will display help for this command

                req.OnExecute(
                            () => {
                                //config with configKey.Value
                                if(accounts.HasValue())
                                {
                                    //add in accounts say
                                }
                                // use cmds.Values
                                return 0;
                            });
            });

            // and again for other commands - first param to request.Command is the required 1st arg in command line to run that option

            // it is possible to have global options && On Execute but not args. not sure how it mixes with commands default?? as well??

            request.HelpOption("-? | -h | --help"); //this will list supported commands

            request.Execute(args);
        }
    }            
```

Note that options can be `CommandOptionType.MultipleValue` - use Values rather than value to get the values
multi value options always require the switch in front of the option, e.g. `--mvo=value1 --mvo value2` (note the `=` is optional.)

Arguments have no switch e.g. `app.exe comand arg1 arg2` and can be mixed with switches

## Important 
if running the console app with `dotnet run` use `dotnet run -- <<app's args>>` to stop any `<<app's args>>` that match the dotnet command args being consumed by dotnet e.g. -h

