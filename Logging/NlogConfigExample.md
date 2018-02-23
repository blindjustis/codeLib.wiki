# Two Nlog Configs

## Production

Example logs to file and Azure App Insights `Microsoft.ApplicationInsights.NLogTarget`

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      internalLogLevel="Warn"
      internalLogFile="logs\internal-nlog.txt">

  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
    <add assembly="Microsoft.ApplicationInsights.NLogTarget" />
  </extensions>

  <!-- define various log targets -->
  <targets>
    <!-- write logs to file -->
    <target xsi:type="File" 
            name="f" 
            fileName="logs/nlog-all.log"            
            archiveFileName="archives/log.{#}.txt"
            archiveEvery="Day"
            archiveNumbering="Rolling"
            maxArchiveFiles="9"
            layout="${longdate}|${event-properties:item=EventId.Id}|${aspnet-traceidentifier}|${aspnet-item:variable=coid}|${logger}|${uppercase:${level}}|${message}|${exception:format=toString}" />
    
  <target type="ApplicationInsightsTarget" name="ai" />

  </targets>

  <rules>
    <!--All logs, including from Microsoft-->
    <logger name="*" minlevel="Trace" writeTo="ai,f" />

  </rules>
</nlog>
```

## Development

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      internalLogLevel="Warn"
      internalLogFile="logs\internal-nlog.txt">

  <extensions>
    <add assembly="NLog.Web.AspNetCore"/>
    <add assembly="Microsoft.ApplicationInsights.NLogTarget" />
  </extensions>

  <!-- define various log targets -->
  <targets>
    <!-- write logs to file -->
    <target xsi:type="File" name="f" fileName="logs\nlog-all-${shortdate}.log"
                 layout="${longdate}|${event-properties:item=EventId.Id}|${aspnet-traceidentifier}|${aspnet-item:variable=coid}|${logger}|${uppercase:${level}}|${message}|${exception:format=toString}" />
    
    <target xsi:type="ColoredConsole" name="c" layout="${longdate} ${uppercase:${level}} ${message} ${exception:format=toString}" />
    
  </targets>

  <rules>
    <!--All logs, including from Microsoft-->
    <logger name="*" minlevel="Trace" writeTo="f,c" />

  </rules>
</nlog>
```