# Webjobs

Note that to publish a web job you need to add the nuget package `Microsoft.Web.WebJobs.Publish`

If the powershell script fails, you may need to add:

```xml
  <Import Project="..\packages\Microsoft.Web.WebJobs.Publish.1.0.12\tools\webjobs.targets" Condition="Exists('..\packages\Microsoft.Web.WebJobs.Publish.1.0.12\tools\webjobs.targets')" />
```

(note the version may change) To the bottom of the project file after:

```xml
<Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
```

 