The combination of EF code first, azure, and the simple membership provider means that the EF automatic migrations don't work.  

The problem is that the automatic migrations wants to remove the tables, but the model table has a link to the membership provider link.  Those fail.

Instead, what we have to do is follow the manual migrations strategy for our model.

Here's a good tutorial on how to do it:

http://msdn.microsoft.com/en-us/data/JJ591621.aspx

We pretty much follow whats there, with the following differences:
1. Make sure to use the package manager console to apply the migrations locally.
1. Use the update-Migrations command to generate a script that runs against the Azure DB.
