As of [version 2.8](https://github.com/otykier/TabularEditor/releases/tag/2.8), table metadata can now automatically be imported from relational data sources using SQL, OLE DB or ODBC providers. You can find the new UI under "Model" > "Import Tables..."

![image](https://user-images.githubusercontent.com/8976200/49701342-89a55400-fbeb-11e8-84c9-4ee7e13b452d.png)

### A note on Legacy vs. Structured Data Sources
As there is currently no way for Tabular Editor to infer the metadata returned from M (Power Query) expressions, this UI only supports Legacy (aka. Provider) Data Sources. If you must use Structured Data Sources, you can still use a temporary Legacy connection to import the table schema initially (assuming your data source can be accessed through SQL, OLE DB or ODBC), and then manually switch the partitions on the imported tables, to use the Structured Data Sources. If you are importing data from "exotic" data sources, such as web services, Azure Data Lake Storage, etc. schema metadata can not be imported automatically, but there's still an option of providing the metadata information [through the clipboard](https://github.com/otykier/TabularEditor/wiki/Importing-Tables#power-query-data-sources).

### Importing Tables

If you already have a Legacy Data Source in your model, you can right click it, and choose "Import Tables...". Tabular Editor will attempt to connect using the data provider and credentials specified in the Data Source. If succesful, you should get a list of all the databases, tables and views accessible through the Data Source:

![image](https://user-images.githubusercontent.com/8976200/49701892-35ea3900-fbf2-11e8-951a-8858179426c6.png)

Clicking a table or view on the left-hand side will display a preview of the data on the right. You can deselect columns that you do not want to include, although [the data import best practice](https://www.sqlbi.com/articles/data-import-best-practices-in-power-bi/) suggests to always use views, and include only columns in those views that are needed in the Tabular Model. The UI will show you the resulting SQL query. By default, Tabular Editor will import a table/view using `SELECT * FROM ...`, but if you toggle any column in the preview, the resulting query will include an explicit list of columns. To switch back to `SELECT * FROM ...`, toggle the "Select all columns" checkbox in the upper right corner.

You can select multiple tables/views to import at once. When you click "Import", all selected tables/views will be imported as new tables with all columns populated from the metadata. A single partition will be created on each table, holding the resulting SQL query from the UI.

That's it! No more going back and forth between Tabular Editor and SSDT.

### Importing without a pre-existing Data Source

If your model does not yet contain any data sources, you can import tables by going to the "Model" menu and clicking "Import Tables...". The resulting UI looks like this:

![image](https://user-images.githubusercontent.com/8976200/49702141-74cdbe00-fbf5-11e8-8a88-5bc2a0a6c80d.png)

Leaving the selection at "Create a new Data Source and add it to the model" will display the Connection Dialog UI when clicking "Next". This dialog lets you specify the connection details:

![image](https://user-images.githubusercontent.com/8976200/49702167-a5adf300-fbf5-11e8-8d06-d6670ad456d4.png)

When clicking "OK", a (Legacy) Data Source using the specified connection will be created in your model, and you will be taken to the import page shown above.

The next option on the list, "Use a temporary connection", will not cause a new Data Source to be added to the model. This means that you are responsible for assigning a Data Source to the partitions of the newly imported table, before deploying the model.

The last option, "Manually import metadata from another application", is used when you want to import a new table based on a list of column metadata. This is useful for Structured (Power Query) Data Sources, [see below](https://github.com/otykier/TabularEditor/wiki/Importing-Tables#power-query-data-sources).

### Changing the source of a table

Another way to bring up the import page, is to right-click on an existing table (that uses a Legacy Data Source), and choose "Select Columns...". If that table was previously imported using the UI, the import page should show up with the source table/view and imported columns pre-selected. You may add/remove columns or even choose an entirely different table to be imported in place of the table you selected in your model. Keep in mind that any columns in your table, that were deselected or no longer exists in your source table/view will be removed from your model. You can always undo operations such as this using CTRL+Z.

### Refreshing Table Metadata

As of version 2.8, Tabular Editor has a new UI feature that lets you easily check for schema drift. That is, detecting columns that had their data type changed, or were added or removed to source tables and views. This check may be invoked at the Model level (again, this only applies to Legacy Data Sources), at the Data Source level, at the Table level or at the Partition level. This is done by right-clicking the object and choosing "Refresh Table Metadata..."

![image](https://user-images.githubusercontent.com/8976200/49702346-7e582580-fbf7-11e8-9a62-04c6963179e5.png)

Changes are detected based on the "Source Column" and "Data Type" properties of all data columns on the respective tables. If any changes are detected, Tabular Editor will display the above UI, detailing the changes. You may deselect changes that you do not want to apply to your model, although keep in mind that some changes may cause processing errors (for example, source columns that do not exist in the source table/view/query).

This mechanism (as well as the Import Table UI) uses the FormatOnly-flag, when querying the metadata from the source. This means that you can have table partitions that use Stored Procedures. The FormatOnly-flag ensures that the Stored Proc is never executed directly. Instead, static analysis is performed by the server, in order to return only metadata describing the result set that would be returned from the Stored Proc upon execution. Depending on your RDBMS, there may be some limitations of the FormatOnly-flag when used with Stored Procedures. For more information on this topic when using SQL Server as a data source, please see [this article](https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-describe-first-result-set-transact-sql?view=sql-server-2017#remarks).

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