# Visual Studio on the Mac

## Entity Framework

After adding
```xml
	<ItemGroup>
		<PackageReference Include="MySql.Data.EntityFrameworkCore" Version="6.10.6" />
		<PackageReference Include="MySql.Data.EntityFrameworkCore.Design" Version="6.10.6" />
		<PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="2.0.1" />
	</ItemGroup>
	<ItemGroup>
		<DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools" Version="2.0.1" />
		<DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.1" />
	</ItemGroup>
```

you need to run 

```bash
dotnet restore
```

to be able to do migrations - the restore done automatically by the IDE doesn't do it.