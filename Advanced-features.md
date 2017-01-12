In addition to the features mentioned in the [Features at a glance](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance) article, Tabular Editor also supports the following features for advanced usage:

* Roles and Row-Level Security
* View table partition definitions
* DAX expression editor with syntax highlighting (for measures and calculated columns)
* Script editor for batch operations
* Custom actions to boost productivity
* Scripting/referencing objects as DAX/TMSL/TOM(C#)
* Deployment Wizard supporting partial deployment
* Command-line deployment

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
## Deployment Wizard
## Command-line Deployment
