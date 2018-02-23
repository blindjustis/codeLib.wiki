# Configuration

see also asp.net.Startup in this folder

To bind the content of configuratin to a class without IOptions, you need to 
reference the package `Microsoft.Extensions.Configuration.Binder`

The you can:

```csharp
var dict = new Dictionary<string, string>
            {
                {"Profile:MachineName", "Rick"},
                {"App:MainWindow:Height", "11"},
                {"App:MainWindow:Width", "12"},
                {"App:MainWindow:Top", "13"},
                {"App:MainWindow:Left", "14"}
            };

var builderCfg = new ConfigurationBuilder();
builderCfg.AddInMemoryCollection(dict);

IConfigurationRoot Configuration = builderCfg.Build();

Console.WriteLine($"Hello {Configuration["Profile:MachineName"]}");

var window = new TestMore();
Configuration.GetSection("App:MainWindow").Bind(window);

Console.WriteLine($"{window.Height} {window.Left} {window.Top} {window.Width}");
```

Note that the JSON tree is built from the `App:` just like Azure or environment configuration.