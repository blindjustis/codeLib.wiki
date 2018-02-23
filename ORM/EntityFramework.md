# Entity Framework

##SQL logging
In the DbContext, there is a Log property.
It expects a delegate that takes a string as a parameter.

	this.Database.Log = Console.Writeline;  // or log.Trace etc. or s => somefn(s,...)

## Delete
Create object with correct key, attach it and then:

	Context.Entry(obj).State = EntityState.Deleted;
	
## Execute Query
You can execute SQL directly with `Ctx.DataBase.ExecuteSqlCommand`

  