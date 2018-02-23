# Application Insights

If you add application insights to a solution
Make sure you add  `.UseApplicationInsights()` to the `WebHostBuilder`
in `Program::Main` after `.UseStartup<Startup>()`

```csharp
    var config = new ConfigurationBuilder()
        .AddCommandLine(args)
        .AddEnvironmentVariables(prefix: "ASPNETCORE_")
        .Build();

    var host = new WebHostBuilder()
        .UseConfiguration(config)
        .UseKestrel()
        .UseContentRoot(Directory.GetCurrentDirectory())
        .UseIISIntegration()
        .UseStartup<Startup>()
        .UseApplicationInsights()
        .Build();

    host.Run();
```