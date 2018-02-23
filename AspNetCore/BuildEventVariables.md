# Build Event Variables

To use build event variables in .net core, you must edit the project file directly:

Remove the sdk attribute from the top level Project element
and edit the file like this (For a Command line project – remove the .Web  from the Sdk attributes I.e. use  Microsoft.NET.Sdk in place of Microsoft.NET.Sdk.Web):

## Before

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp1.1</TargetFramework>
    <PreBuildEvent>echo $(ProjectDir)</PreBuildEvent>
    <PostBuildEvent>echo $(ProjectDir)</PostBuildEvent>
  </PropertyGroup>
  
</Project>

```

## After

```xml
<Project>

  <Import Sdk="Microsoft.NET.Sdk.Web" Project="Sdk.props" />
  
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp1.1</TargetFramework>
    <!-- etc etc -->
  </PropertyGroup>

  <Import Sdk="Microsoft.NET.Sdk.Web" Project="Sdk.targets" />

  <PropertyGroup>
    <PreBuildEvent>echo $(ProjectDir)</PreBuildEvent>
    <PostBuildEvent>echo $(ProjectDir)</PostBuildEvent>
  </PropertyGroup>

  <!-- Rest of project -->
  
</Project>
```