# Entity Framework New

To add entity framework to a Console Application:

Add either of

```xml
    <PackageReference Include="Microsoft.EntityFrameworkCore.InMemory" Version="1.1.1" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="1.1.1" />
```

e.g. SQL Server

```xml
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="1.1.2" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="1.1.2" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="1.1.1" />
    <PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="1.1.2" />
    <PackageReference Include="AutoMapper" Version="6.0.2" />
  </ItemGroup>

  <ItemGroup>
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="1.0.0" />
  </ItemGroup>
```

note that to initialise the in memory database:

```csharp
            protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
            {
                optionsBuilder.UseInMemoryDatabase("Name for the database - can be shared ");
            }
```

## Migrations

you need to add the follwing to the project manually

```xml
  <ItemGroup>
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="1.0.0" />
  </ItemGroup>
  ```

and add the nuget package: `Microsoft.EntityFrameworkCore.Design`

### NOTE appsettings needs to be configured to copy to the output directory for migrations if it is used.

## Inheritance

starting from a schema of:

```csharp
        public class Account
        {
            public Guid Id { get; set; }

            public string Name { get; set; }
        }
```     

with data in the database.

Lets say you want to add two subtypes ( the existing rows corespond to one of the sub types )   

```csharp
       public abstract class Account
        {
            public Guid Id { get; set; }

            public string Name { get; set; }
        }

        public class VatAccount : Account
        {
            public Guid Link { get; set; }
        }

        public class AnalysisAccount : Account
        {

        }
```

To get the migration make sure entity framework knows about the derived types
in the context:

```csharp
    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.Entity<VatAccount>();
        builder.Entity<AnalysisAccount>();

        base.OnModelCreating(builder);
    }
```         

To update teh datasbe in this case you would need to edit the migration,
setting teh default for the descriminator column to the type of the existing rows
(`AnalysisAccount` in this case):

```csharp
    public partial class inheritance : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.AddColumn<string>(
                name: "Discriminator",
                table: "Accounts",
                nullable: false,
                defaultValue: "AnalysisAccount");

            migrationBuilder.AddColumn<Guid>(
                name: "Link",
                table: "Accounts",
                nullable: true);
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropColumn(
                name: "Discriminator",
                table: "Accounts");

            migrationBuilder.DropColumn(
                name: "Link",
                table: "Accounts");
        }
    }
```    
