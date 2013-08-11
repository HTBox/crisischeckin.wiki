The combination of EF code first, azure, and the simple membership provider means that the EF automatic migrations don't work.  

The problem is that the automatic migrations wants to remove the tables, but the model table has a link to the membership provider link.  Those fail.

Instead, what we have to do is follow the manual migrations strategy for our model.

Here's a good tutorial on how to do it:

http://msdn.microsoft.com/en-us/data/JJ591621.aspx

We pretty much follow whats there, with the following differences:
1. Make sure to use the package manager console to apply the migrations locally.
1. Use the update-Migrations command to generate a script that runs against the Azure DB.


---
Setting up the initial database:
1. Create an initial database with no tables
2. Open the package manager console, choose the Models project from the dropdown list and type Update-Database
---
Running migrations after the initial database has been created:
1. Open the package manager console, choose the Models project and type Update-Database
---
Creating migrations:
1. First confirm that there are no migrations pending by opening the package manager console, choosing the Models project and typing Update-Database
2. Make the changes to the model and context for the database
3. After completing your changes, go to the package manager console and type Add-Migration [MigrationName], ex. Add-Migration MyNewMigration.  This will add a new migration to the model project.
4. Make any necessary customizations to the migration script.
5. Open the package manager console, choose the Models project and type Update-Database -Script -SourceMigration: [Source Migration Name] -TargetMigration: [New Migration Name]. ex. Update-Database -Script -SourceMigration: InitalDBCreation -TargetMigration: AddClusters.  This will open a SQL script in a new window.
6. Save the SQL script to the project in the MigrationScripts folder and commit your changes.

NOTE: A system table is created that tracks the migrations.  If a migration is run once, it will update the migration system table so that it can't be run again.