# Tabular Editor
Tabular Editor is a tool that lets you easily manipulate and manage measures, calculated columns, display folders, perspectives and translations in SQL Server Analysis Services Tabular Models (from Compatibility Level 1200 and onwards). The tool is written entirely in .NET WinForms (C#).

* [Download Tabular Editor v. 2.0](https://github.com/otykier/TabularEditor/releases/latest)

### Prerequisites
Tabular Editor uses the [Tabular Object Model](https://msdn.microsoft.com/en-us/library/mt706505.aspx) to load and save metadata to and from Model.bim files or existing databases. For this reason, make sure you have the latest AMO libraries available before installing Tabular Editor. They can be downloaded from the [SQL Server 2016 Feature Pack](https://www.microsoft.com/en-us/download/details.aspx?id=52676) (Click "Download" and choose either "\X64\SQL_AS_AMO.msi" or "\X86\SQL_AS_AMO.msi").

## Introduction
Essentially, Tabular Editor provides a UI for editing the metadata making up an Analysis Services Tabular Model. The main difference between using Tabular Editor for editing a model versus using Visual Studio, is that Tabular Editor does not load any _data_ - only _metadata_. This means that no validations or calculations are performed when you create and modify measures, display folders, etc. Validations and calculations are performed only when the user chooses to persist the changes to the database. This provides a better developer experience for medium to large sized models, which tend to be slow to work with in Visual Studio.

Additionally, Tabular Editor has a lot of [features](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance) that will generally boost your productivity and make certain tasks easier.