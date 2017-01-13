In addition to the features mentioned in the [Features at a glance](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance) article, Tabular Editor also supports the following features for advanced usage:

* [Roles and Row-Level Security](https://github.com/otykier/TabularEditor/wiki/Advanced-features#roles-and-row-level-security)
* [View table partition definitions](https://github.com/otykier/TabularEditor/wiki/Advanced-features#view-table-partitions)
* [DAX expression editor with syntax highlighting (for measures and calculated columns)](https://github.com/otykier/TabularEditor/wiki/Advanced-features#dax-expression-editor)
* [Script editor for batch operations](https://github.com/otykier/TabularEditor/wiki/Advanced-features#script-editor)
* [Custom actions to boost productivity](https://github.com/otykier/TabularEditor/wiki/Advanced-features#custom-actions)
* [Scripting/referencing objects as DAX/TMSL/TOM(C#)](https://github.com/otykier/TabularEditor/wiki/Advanced-features#scriptingreferencing-objects)
* [Deployment Wizard supporting partial deployment](https://github.com/otykier/TabularEditor/wiki/Advanced-features#deployment-wizard)
* [Command-line deployment](https://github.com/otykier/TabularEditor/wiki/Advanced-features#command-line-deployment)
* [Metadata Backup](https://github.com/otykier/TabularEditor/wiki/Advanced-features#metadata-backup)

## Roles and Row-Level Security
As of version 2.1, Roles are now visible in the Explorer Tree. You can right-click the tree to create new roles, delete or duplicate existing roles. Since you cannot set the members of a role through Tabular Editor (you would have to use Management Studio for that), the [Deployment Wizard]() does not deploy role members by default.

The biggest advantage of working with Roles through Tabular Editor, is that each Table object has a "Row Level Filters" property, which lets you view and edit the filters defined on that table, across all roles:

![](https://raw.githubusercontent.com/otykier/TabularEditor/master/Documentation/RLSTableContext.png)

Of course, you can also view the filters across all tables in one particular role, similar to the UI of SSMS or Visual Studio:

![](https://raw.githubusercontent.com/otykier/TabularEditor/master/Documentation/RLSRoleContext.png)

## View Table Partitions
## DAX Expression Editor
## Script Editor
## Custom Actions
## Scripting/referencing objects
You can use drag-and-drop functionality, to script out objects in the following ways:

* Drag one or more objects to another Windows application (text editor or SSMS)
JSON code representing the dragged object(s) will be created. When dragging the Model node, a Table, a Role or a Data Source, a "createOrReplace" script is created.

Dragging an object (measure, column or table) into the DAX expression editor, will insert a fully-qualified DAX-reference to the object in question.

Dragging an object to the Advanced Script editor, will insert the C# code necessary to access the object through the TOM tree.
## Deployment Wizard
## Command-line Deployment
## Metadata Backup
If you wish, Tabular Editor can automatically save a backup copy of the existing model metadata, prior to each save (when connected to an existing database) or deployment. This is useful if you're not using Version Control software, but still need to rollback to a previous version of your model.

To enable this setting, go to "File" > "Preferences", and choose a folder to place the metadata backups:

![](https://raw.githubusercontent.com/otykier/TabularEditor/master/Documentation/BackupPreferences.png)

If the setting is enabled, a compressed (zipped) version of the existing model metadata will be saved to this location whenever you use the Deployment Wizard, or when you click the "Save" button while connected to a (workspace) database.