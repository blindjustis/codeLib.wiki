# Command Line Arguments

Using Package `ManyConsole`

Main function:

    class Program
    {

        static int Main(string[] args)
        {
             // locate any commands in the assembly (or use an IoC container, or whatever source)
            var commands = GetCommands();

            // optionally, include ConsoleModeCommand if you want to allow the user to run
            // commands from the console.
            ConsoleModeCommand consoleRunner = new ConsoleModeCommand(GetCommands);
            commands = commands.Concat(new[] { consoleRunner });

            // run the command for the console input
            return ConsoleCommandDispatcher.DispatchCommand(commands, args, System.Console.Out);
        }

        static IEnumerable<ConsoleCommand> GetCommands()
        {
            return ConsoleCommandDispatcher.FindCommandsInSameAssemblyAs(typeof(Program));
        }
    }

This will allow the usr to execute commands like:

    public class InitCMD : ConsoleCommand
    {
        private string _connectionName;
        private bool verbose;
        
        public InitCMD()
        {
            IsCommand("init", "Description");
            Options = new OptionSet
            {
                {"cn|connection","description", val => _connectionName = val},
                {"v|verbose", "All Data Dumped", val => verbose = val != null}
            };

            SkipsCommandSummaryBeforeRunning();
        }
        
        public override int Run(string[] remainingArguments)
        {
        }
    }
    
 by running <program> init -cn=<value> 
 
 And in this case it wont display a command summary before executing Run.
 
 Boolean options of the form: -flag, --flag, and /flag. Boolean parameters can have a `+' or `-' appended 
 to explicitly enable or disable the flag (in the same fashion as mcs -debug+). 
 For boolean callbacks, the provided value is non-null for enabled, and null for disabled.
 
 Value options with a required value (append `=' to the option name) or 
 an optional value (append `:' to the option name). 
 The option value can either be in the current option (--opt=value) or 
 in the following parameter (--opt value). 
 The actual value is provided as the parameter to the callback delegate, 
 unless it's (1) optional and (2) missing, in which case null is passed.
 
 Bundled parameters which must start with a single `-' and consists of a sequence of (optional) 
 boolean options followed by an (optional) value-using option 
 followed by the options's vlaue. 
 In this manner, -abc would be a shorthand for -a -b -c, and -cvffile would be shorthand for 
 -c -v -f=file (in the same manner as tar(1)).
 
 Option processing is disabled when -- is encountered. 