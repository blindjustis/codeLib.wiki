# Nlog

Here is a basic Nlog configuration which will include exceptions:

``` xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd NLog.xsd"
      autoReload="true"
      throwExceptions="false"
      internalLogLevel="Off" internalLogFile="c:\temp\nlog-internal.log" >

  <targets>
    <!--
    Writing events to the a file with the date in the filename. 
    -->
    <target xsi:type="File" name="f" fileName="${basedir}/logs/${shortdate}.log"
            layout="${longdate} ${uppercase:${level}} ${message} ${exception:format=tostring}" />

    <target xsi:type="ColoredConsole"
        name="c"
        layout="${longdate} ${uppercase:${level}} ${message} ${exception:format=tostring}"
        useDefaultRowHighlightingRules="true" />
        
  </target>
    
  </targets>

  <rules>
    <!--
    Write all events with minimal level of Debug (So Debug, Info, Warn, Error and Fatal, but not Trace)  to "f"
    -->
    <logger name="*" minlevel="Debug" writeTo="f,c" />
    
  </rules>
</nlog>
```

## rules
Note that logging rules can be marked as final:

```xml
<logger name="SomeNamespace.Component.*" minlevel="Trace" writeTo="logfile" final="true" />
<logger name="*" minlevel="Debug" writeTo="f,c" />
```

this means that a log message that matches the rule will stop at this point. 
In this case all Trace or higher messages from loggers matching `SomeNamespace.Component.*`
will go to the logger `logfile` and will not match the next rule and be sent to the loggers `f` or `c`
even though they match the pattern.

## targets

Targets can use a wrapper to modify their behaviour:

```xml
   <targets>
        <target name="asyncFile" xsi:type="AsyncWrapper">
            <target name="logfile" xsi:type="File" fileName="file.txt" />
        </target>
    </targets>
```

In this case the log writes wil be asynchronous, improving the callers latency.

Nlog provides 

    ImpersonatingWrapper - Impersonates another user for the duration of the write.
    AsyncWrapper - Provides asynchronous, buffered execution of target writes.
    FallbackGroup - Provides fallback-on-error.
    FilteringWrapper - Filters log entries based on a condition.

## layout
