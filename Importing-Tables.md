As of [version 2.7.2](https://github.com/otykier/TabularEditor/releases), table metadata can now automatically be imported from any OLE DB data source. You can find the new UI under "Model" > "Import Table..."

![image](https://user-images.githubusercontent.com/8976200/41611703-f8eb8cfe-73f0-11e8-9eec-092b123bead8.png)

While this is currently a one-off operation, the next version of Tabular Editor will improve this feature to also let you update table metadata from the source, and there will also be a feature that lets you do this across all tables in the model (similar to the "Refresh Data View" functionality in multidimensional models).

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

