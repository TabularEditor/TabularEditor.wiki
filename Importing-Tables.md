As of [version 2.7.2](https://github.com/otykier/TabularEditor/releases), table metadata can now automatically be imported from any OLE DB data source. You can find the new UI under "Model" > "Import Table..."

![image](https://user-images.githubusercontent.com/8976200/41611703-f8eb8cfe-73f0-11e8-9eec-092b123bead8.png)

While this is currently a one-off operation, future versions of Tabular Editor will improve this feature to also let you update table metadata from the source, and there will also be a feature that lets you do this across all tables in the model (similar to the "Refresh Data View" functionality in multidimensional models).

### Legacy Data Sources
To import table metadata using Tabular Editor, make sure you have a (Legacy) Data Source in your model that uses any OLEDB provider or the SQLNCLI10 or SQLNCLI11 provider. This data source is only used for obtaining the schema metadata. After you create the table, you can change the data source of the table partitions if you need to use a different data source during processing. 

To create a new data source, right click on "Data Sources" and choose "New Data Source (Legacy)":

![image](https://user-images.githubusercontent.com/8976200/41611797-3db0e032-73f1-11e8-846a-952dd03ef0ba.png)

Give your data source a name, such as "MetadataImportSource" and fill out the Connection String property. Examples:

**SQL Server connection string with integrated security**
```
Provider=SQLNCLI11;Data Source=<<server name>>;Integrated Security=SSPI;Persist Security Info=false;Initial Catalog=<<database name>>
```

**SQL Server connection string with user/password**
```
Provider=SQLNCLI11;Data Source=<<server name>>;User ID=<<user id>>;Password=<password>;Initial Catalog=<database name>
```

**Azure SQL Database with user/password**
```
Provider=SQLNCLI11;Data Source=tcp:<<servername>>.database.windows.net,1433;Initial Catalog=<<database name>>;User ID=<<user id>>;Password=<<password>>
```

When you're ready to import a table, choose "Import Table..." from the "Model" menu, and select the data source you want to use for reading metadata from the drop down. Then, provide the SQL query that will populate your table with data and click "Import table metadata from query". **Note**, this query will be executed with the SCHEMA_ONLY option, meaning no data will actually be queried. Instead, metadata is returned to Tabular Editor, which will then display the schema on the right side of the dialog:

![image](https://user-images.githubusercontent.com/8976200/41612143-4da540f4-73f2-11e8-84b6-2c61c847c6cb.png)

Before you hit "Import", you can remove columns that you don't want imported, change data types or rename imported columns, [although it is usually best to do that in the source](https://www.sqlbi.com/articles/data-import-best-practices-in-power-bi/).

After clicking "Import", a new table with the chosen columns will be created. Provide a name for the table, and notice that the table includes one partition which uses the same query that you specified in the Import Table dialog:

![image](https://user-images.githubusercontent.com/8976200/41612206-79f69e0a-73f2-11e8-92cc-8c7ea2e07cc7.png)

That's it! No more going back and forth between Tabular Editor and SSDT.

### Power Query data sources

Tabular Editor can unfortunately not parse Power Query (M) expressions, in order to infer column metadata. If your model is using structured (Power Query) data sources, the technique described above requires you to add a non-structured (legacy) data source to your model, and then manually specifying a SQL statement corresponding to the data returned by the Power Query expression for any table you wish to import.

As this might not always be possible (for example when the source data does not reside on an OLE DB data source), there's a different technique you can use to quickly import a table schema into Tabular Editor.

If you press the "Import table metadata from clipboard" button on the "Power Query Schema" tab, Tabular Editor will try to read schema data from the clipboard, in order to create a new table based on that schema.

Such a schema can be created using the Power Query UI of Excel or Power BI Desktop. The trick is to use the [`Table.Schema( < ... > )`](https://msdn.microsoft.com/en-us/query-bi/m/table-schema) M-function. For example, having defined a query that returns the data you want to import within the Power Query UI, instead of clicking the "Close & Load" button, click the "Advanced Editor" button and add a new transform step as shown below:
![image](https://user-images.githubusercontent.com/8976200/47349678-69a9e780-d6b4-11e8-9000-a3afefbaa5ed.png)

The argument to the `Table.Schema()` function should be the name of the last step in your original query, in this case `#"Changed type1"`:
![image](https://user-images.githubusercontent.com/8976200/47349794-a5dd4800-d6b4-11e8-88e7-f146eee2f9ed.png)

This will return the full schema of the table, which contains a lot of information:
![image](https://user-images.githubusercontent.com/8976200/47349992-171cfb00-d6b5-11e8-8c94-71306cd40f29.png)

Tabular Editor only needs to know the metadata contained in the "Name" and "TypeName" columns, in order to perform the import. Any other columns contained in the clipboard are ignored. Selecting the first 3 columns as shown on the screenshot above, and pressing CTRL+C, will put the following data into the clipboard:

```
Name	Position	TypeName
Rank	0	Int64.Type
Country (or dependent territory)	1	Text.Type
Population	2	Number.Type
Date	3	Date.Type
% of world population	4	Percentage.Type
Source	5	Text.Type
```

Hitting the "Import table metadata from clipboard" within Tabular Editor, while this data is in the clipboard, will let you import the metadata as a new table:

![image](https://user-images.githubusercontent.com/8976200/47350105-5f3c1d80-d6b5-11e8-96e7-cec8cd2e3bf8.png)

In general, when importing metadata this way (not necessarily from the Power Query UI), you just need to make sure that your clipboard contains tabulator separated data, with at least a "Name" column and a "Type" column. Any values specified in the "Type" column will be converted to Analysis Services Tabular Model data types according to the following specification:

| Value in clipboard (case insensitive) | Imported column type |
| --- | --- |
| any.type | Text |
| text.type | Text |
| text | Text |
| string | Text |
| char | Text |
| nchar | Text |
| varchar | Text |
| nvarchar | Text |
| number.type | Real |
| percentage.type | Real |
| duration.type | Real |
| number | Real |
| real | Real |
| float | Real |
| single | Real |
| double | Real |
| currency.type | Currency |
| currency | Currency |
| decimal | Currency |
| numeric | Currency |
| money | Currency |
| smallmoney | Currency |
| int64.type | Integer |
| int | Integer |
| integer | Integer |
| whole | Integer |
| byte | Integer |
| bigint | Integer |
| smallint | Integer |
| tinyint | Integer |
| int32 | Integer |
| int64 | Integer |
| long | Integer |
| datetimezone.type |Date/Time |
| datetime.type |Date/Time |
| date.type |Date/Time |
| time.type |Date/Time |
| datetime |Date/Time |
| date |Date/Time |
| time |Date/Time |
| logical.type | Boolean |
| boolean | Boolean |
| bool | Boolean |
| bit | Boolean |

Any other types not specified above will be imported as Text.