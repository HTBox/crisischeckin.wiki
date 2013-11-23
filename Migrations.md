The combination of EF code first, azure, and the simple membership provider means that the EF automatic migrations don't work. The automatic migrations want to remove the tables, but the model table has a link to the membership provider link. Those fail.

Instead, we follow the [manual migrations strategy][1] for our model. We pretty much follow what's there, with the following differences:

 1. Make sure to use the package manager console to apply the migrations locally.
 1. Use the update-Migrations command to generate a script that runs against the Azure DB.

### Initial Database Setup

 1. Create an initial database with no tables.
 1. Open the package manager console, choose the Models project from the dropdown list and type `Update-Database`.

### Running Migrations

 1. Open the package manager console, choose the Models project and type `Update-Database`.

### Creating Migrations

 1. Confirm that there are no migrations pending. Open the package manager console, choose the Models project and type `Update-Database`.
 1. Make the changes to the model and context for the database.
 1. In the package manager console, add a new migration to the Models project.

  ```powershell
  PS> Add-Migration [MigrationName]
  ```

 1. Make any necessary customizations to the migration script.
 1. Open the package manager console, choose the Models project, and update the database (this will open a SQL script in a new window). 

  ```powershell
  PS> Update-Database -Script -SourceMigration [Source Migration Name] -TargetMigration [New Migration Name] 
  ```

 1. Save the SQL script to the project in the `MigrationScripts` folder and commit your changes.

NOTE: A system table is created that tracks the migrations.  If a migration is run once, it will update the migration system table so that it can't be run again.

 [1]: http://msdn.microsoft.com/en-us/data/JJ591621.aspx