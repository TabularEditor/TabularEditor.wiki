# Tabular Editor
Tabular Editor is a tool that lets you easily manipulate and manage measures, calculated columns, display folders, perspectives and translations in Analysis Services Tabular and Power BI XMLA Models (from Compatibility Level 1200 and onwards). The tool is written entirely in .NET WinForms (C#).

![](https://raw.githubusercontent.com/otykier/TabularEditor/master/Documentation/Main%20UI%202_1.png)

* [Download Tabular Editor v. 2.9.8 for SQL Server 2016, 2017, 2019, Azure Analysis Services and Power BI XMLA](https://github.com/otykier/TabularEditor/releases/latest)

### Prerequisites
Tabular Editor uses the [Tabular Object Model](https://docs.microsoft.com/en-us/bi-reference/tom/introduction-to-the-tabular-object-model-tom-in-analysis-services-amo) to load and save metadata to and from Model.bim files or existing databases. If you download the standalone (.zip) version of Tabular Editor, make sure you have the latest AMO libraries available. They can be downloaded from the [Azure Analysis Services Client Libraries](https://docs.microsoft.com/en-us/azure/analysis-services/analysis-services-data-providers) page (Click "AMO" version 18.4.0.5 or newer). If you choose to download the Tabular Editor .MSI installer, these libraries will be included.

## Documentation
### Webinars
[Webinar: Part1 - Intro to Tabular Editor](https://youtu.be/c-jZMzsvKnM)  
[Webinar: Part2 - Scripting](https://youtu.be/EHs5r3XCkO8)  
[Webinar: Part3 - Best Practice Analyzer](https://youtu.be/5WnN0NG2nBk)  
[Webinar: Part4 - DevOps](https://youtu.be/fzZgXe3MjhI)  

[Webinar: Boosting SSAS Productivity using Tabular Editor](https://www.youtube.com/watch?v=UENChJ_IfRw&feature=youtu.be&t=453)

### Introduction
* [Getting Started](https://github.com/otykier/TabularEditor/wiki/Getting-Started)
* [FAQ](https://github.com/otykier/TabularEditor/wiki/FAQ)
* [SQL Server 2017](https://github.com/otykier/TabularEditor/wiki/SQL-Server-2017-support)
* [Roadmap](https://github.com/otykier/TabularEditor/wiki/Roadmap)

### Feature Overview
* [Basic](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance)
* [Advanced](https://github.com/otykier/TabularEditor/wiki/Advanced-features)

### Advanced Topics
* [Useful Script Snippets](https://github.com/otykier/TabularEditor/wiki/Useful-script-snippets)
* [Advanced Scripting](https://github.com/otykier/TabularEditor/wiki/Advanced-Scripting)
* [Custom Actions](https://github.com/otykier/TabularEditor/wiki/Custom-Actions)
* [Command Line](https://github.com/otykier/TabularEditor/wiki/Command-line-Options)
* [Best Practice Analyzer](https://github.com/otykier/TabularEditor/wiki/Best-Practice-Analyzer)

### For Developers
* TabularEditor.Scripting
* TabularEditor.PlugIn
* [TabularEditor.TOMWrapper](https://github.com/otykier/TabularEditor/wiki/TabularEditor.TOMWrapper)
* [Dynamic LINQ](https://github.com/kahanu/System.Linq.Dynamic/wiki/Dynamic-Expressions)