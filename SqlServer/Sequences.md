# Sequencies

### Create
where dbo.SessionSeq is the name of the sequence created in this case

```sql
create sequence dbo.SessionSeq as int start with 0;
```

### Get next VALUE
```sql
SELECT NEXT VALUE FOR dbo.SessionSeq
```

### Get Current VALUE
Note that this is only useful for debugging - since the value will change in a multi user environment.

```sql
-- run in the database with the sequence
SELECT current_value FROM sys.sequences WHERE name = 'SessionSeq' ;
```

## Old entity Framework

just create the sequence - no stored proc required

```csharp
public async Task<int> GetNextSessionSequenceValue()
{
    var rawQuery = Database.SqlQuery<int>("SELECT NEXT VALUE FOR dbo.SessionSeq;");
    return await rawQuery.SingleAsync();
}
```


## Entity Framework Core Access

Create stored Proc:

```sql
CREATE PROCEDURE [GetNext]
    @Name NVARCHAR(50)
AS
BEGIN
    DECLARE @sql NVARCHAR(200);
    SET @sql = 'SELECT NEXT VALUE FOR ' + @Name + ' as Id';

    exec sp_executesql @sql;
END
```

The Parameter is the name of the seequence.

Access with 

```csharp
//dummy class to access teh values
    public class IntWrap
    {
        public int Id { get; set; }
    }

//in dbcontext - fake table
    public DbSet<IntWrap> SequValues { get; set; }

    //method in the context to get the next value
    public int GetNextSessionSequenceValue()
    {
        // since we have to create the sequence - this is DB first
        // this is a fake dbset to let us call FromSql
        // there is no table

        return SequValues.FromSql("exec [GetNext] 'dbo.SessionSeq'").Single().Id;
    }
```

## or more simply

Skip the stored proc or creating teh sequence in sql
now you can use migrations to cteate the sequence and dont need the stored proc to get the value.

```csharp
//in the context

//dummy class to access teh values
    public class IntWrap
    {
        public int Id { get; set; }
    }

//in dbcontext - fake table
    public DbSet<IntWrap> SequValues { get; set; }

    public int GetNextSessionSequenceValue()
    {
        return SequValues.FromSql(@"
DECLARE @sql NVARCHAR(200);
SET @sql = 'SELECT NEXT VALUE FOR OrderNumbers as Id';
exec sp_executesql @sql;").Single().Id;
    }

    //this will create the sequence through a migration
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasSequence<int>("OrderNumbers");
    }
```


