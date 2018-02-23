# Ildasm

It’s now a Nuget Package : `dotnet-ildasm`

You need to edit the project file too:

```xml
  <ItemGroup>
    <DotNetCliToolReference Include="dotnet-ildasm" Version="*" />
  </ItemGroup>
  ```

You can then (in the root dir for the project)

Type

```cmd
dotnet ildasm path_to_dll_with_dll_name
```


More info at https://github.com/pjbgf/dotnet-ildasm 
