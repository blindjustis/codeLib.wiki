# Tracing WCF Requests
Most important point. To read the logs make sure you have access to SvcTraceViewer.exe.
It is part of the windows sdk and should be in one of the bin directories under
Microsoft/sdks

In the web.config add the following sections:

    <configuration>
        <system.diagnostics>
        <sources>
            <source name="System.ServiceModel"
                    switchValue="Information, ActivityTracing"
                    propagateActivity="true" >
            <listeners>
                <add name="xml"/>
            </listeners>
            </source>
            <source name="System.ServiceModel.MessageLogging">
            <listeners>
                <add name="xml"/>
            </listeners>
            </source>
            <source name="myUserTraceSource"
                    switchValue="Information, ActivityTracing">
            <listeners>
                <add name="xml"/>
            </listeners>
            </source>
        </sources>
        <trace autoflush="true" />
        <sharedListeners>
            <add name="xml"
                type="System.Diagnostics.XmlWriterTraceListener"
                    initializeData="C:\logs\Traces.svclog" />
        </sharedListeners>
        </system.diagnostics>
    </configuration>
    
and

    <configuration>
        <system.serviceModel>
        
            <diagnostics wmiProviderEnabled="true">
                <messageLogging 
                    logEntireMessage="true" 
                    logMalformedMessages="true"
                    logMessagesAtServiceLevel="true" 
                    logMessagesAtTransportLevel="true"
                    maxMessagesToLog="3000" 
                />
            </diagnostics>
        
        </system.serviceModel>
    </configuration>
    
The file C:\logs\Traces.svclog can be read using the UI : SvcTraceViewer.exe

