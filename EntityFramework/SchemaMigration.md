# Schema Migration in EF

## SEE NOTE at BOTTOM on solutions that have a .Net CORE part

Schema migrations are managed through the Package manager console.

The commands are simple:

## To enable schema migration for a project

    Enable-Migrations
    
## To add a migration after updating the model code

    Add-Migration nameOfMigration
    
Each migration is named

## To update the database configured in the config for the application
 
    Update-Database
    
After running the update it is vitally important to check for errors
in the output text. Otherwise - the database may be recreated when the
application first runs.

## Creating a rollup migration:
first, return the database to a known migration state:

    update-database -TargetMigration:"MigrationName"
    
If requied you can roll back all migrations with:

    update-database -TargetMigration:0

Delete all the migrations in your project later than the migration you rolled back to.
    
A new migration can now be created. It will be all the deltas between the rolled back 
schema and the current c# object model.

## Create a script

    update-database -Script 
    
will generate a script to update the current database to the to the highest migration. 

Use the flags `-SourceMigration <String>`  and `-TargetMigration <String>` to create the script for a specific update

Note that it is possible to roll up schema migrations once you have an initial snapshot:
Example output of creating amigration GeneratedUntilDateAdded:

The Designer Code for this migration file includes a snapshot of your current Code First model. 
This snapshot is used to calculate the changes to your model when you scaffold the next migration. 
If you make additional changes to your model that you want to include in this migration, 
then you can re-scaffold it by running 'Add-Migration GeneratedUntilDateAdded' again.

## Column modifications

If you renate a column, the generated migration will typically drop the old column and add
a new one.

You can edit the migration to use:

`RenameColumn("dbo.TestEntities", "Data", "DataString");`

in place of the drop and create - just make sure you maintain this if you regenerate that migration.

*You can generate this behaviour* by adding the Column attribute with the new name on the old field name.
This will generate a RenameColumn, from then on - changing the underlying field's name will Note
require a migration.

Adding a table attribute to change the table name generats a table rename, that will also rename the 
primary key.

## .Net CORE
The commands in the package window need to be prefixed with `EntityFramework\` 
e.g. `EntityFramework\Update-Database`

And the startup project for the solution has to be a full fat .net one.