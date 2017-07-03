# Tabular Editor
Tabular Editor is a tool that lets you easily manipulate and manage measures, calculated columns, display folders, perspectives and translations in SQL Server Analysis Services Tabular Models (from Compatibility Level 1200 and onwards). The tool is written entirely in .NET WinForms (C#).

![](https://raw.githubusercontent.com/otykier/TabularEditor/master/Documentation/Main%20UI%202_1.png)

* [Download Tabular Editor v. 2.4 for SQL Server 2016](https://github.com/otykier/TabularEditor/releases/tag/2.4)
* [Download Tabular Editor v. 2.3 for SQL Server 2017](https://github.com/otykier/TabularEditor/releases/tag/2.3.6331-CL1400)

### Prerequisites
Tabular Editor uses the [Tabular Object Model](https://msdn.microsoft.com/en-us/library/mt706505.aspx) to load and save metadata to and from Model.bim files or existing databases. For this reason, make sure you have the latest AMO libraries available before installing Tabular Editor. They can be downloaded from the [SQL Server 2016 Feature Pack](https://www.microsoft.com/en-us/download/details.aspx?id=52676) (Click "Download" and choose either "\X64\SQL_AS_AMO.msi" or "\X86\SQL_AS_AMO.msi").

## Documentation

### Introduction
* [Getting Started](https://github.com/otykier/TabularEditor/wiki/Getting-Started)
* [FAQ](https://github.com/otykier/TabularEditor/wiki/FAQ)
* [SQL Server 2017](https://github.com/otykier/TabularEditor/wiki/SQL-Server-2017-support)
* [Roadmap](https://github.com/otykier/TabularEditor/wiki/Roadmap)

### Feature Overview
* [Basic](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance)
* [Advanced](https://github.com/otykier/TabularEditor/wiki/Advanced-features)

### Advanced Topics
* [Scripting](https://github.com/otykier/TabularEditor/wiki/Advanced-Scripting)
* [Command Line](https://github.com/otykier/TabularEditor/wiki/Command-line-Options)
* [Best Practice Analyzer](https://github.com/otykier/TabularEditor/wiki/Best-Practice-Analyzer)

### For Developers
* TabularEditor.Scripting
* TabularEditor.PlugIn
* [TabularEditor.TOMWrapper](https://github.com/otykier/TabularEditor/wiki/TabularEditor.TOMWrapper)
* [Dynamic LINQ](https://github.com/kahanu/System.Linq.Dynamic/wiki/Dynamic-Expressions)