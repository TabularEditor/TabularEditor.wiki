Tabular Editor 3.0 now supports editing model metadata loaded from the file system with a simultaneous connection to a database deployed to an instance of Analysis Services. We call this database the _workspace_ database.

This makes the development workflow a lot simpler, since you only need to hit Save (Ctrl+S) once, to simultaneously save your changes to the loaded Model.bim or folder structure files, **and** update the metadata in the workspace database. In a sense, this is very similar to the way SSDT / Visual Studio or Power BI Desktop does, **except that Tabular Editor still lets you control when the database synchronisation happens**, so that you are not interrupted between every little change you make.

To enable this feature, make sure that the "Allow User Options and Workspace Database Connections"-setting is enabled under File > Preferences > Features:

![image](https://user-images.githubusercontent.com/8976200/58166628-862df280-7c8a-11e9-9532-b9e0ca6fb984.png)

The next time you load a model from a Model.bim file or folder structure, you will see the following prompt:

![image](https://user-images.githubusercontent.com/8976200/58166683-a65db180-7c8a-11e9-9df3-be9a716b3ad1.png)

If you click "No", nothing happens, and the model metadata is loaded from the file system into Tabular Editor as usual. The next time you load the same model, Tabular Editor will ask again, unless you chose the "No, don't ask again"-option.

If you click "Yes", Tabular Editor will prompt you for a server name / connection string and (optional) credentials, and present you with a list of databases on that server. This looks similar to the dialog shown when loading model metadata directly from an existing database, but the difference is that you now also have the option of specifying an ID of a database that does not yet exist on the server:

![image](https://user-images.githubusercontent.com/8976200/58179509-a10f5f80-7ca8-11e9-9764-4cb76b9d1a8b.png)

When clicking "OK", the database will be created (or overwritten, if it already exists) using the model metadata in the file system. Furthermore, the next time you load this model from the file system, Tabular Editor will automatically deploy the workspace database and connect to it.

## The User Options file (.tmuo)

To track which workspace database a given model metadata file should use, Tabular Editor 3.0 introduces a new file of type .tmuo (short for Tabular Model User Options).

The .tmuo file is just a simple json document with the following content:

```json
{
  "UseWorkspace": true,
  "WorkspaceConnection": "Data Provider=MSOLAP;Data Source=localhost",
  "WorkspaceDatabase": "AdventureWorks_WS_Feature123"
}
```

When loading model metadata from a file or folder structure, Tabular Editor looks for the presence of a .tmuo file within the same directory as the loaded model file. The name of the .tmuo file must have the pattern: `<modelfilename>.<username>.tmuo`, thus, if my file is named Model.bim, and my username is "DO", I will have a .tmuo file for this model called `Model.do.tmuo`. If my model had been saved as a folder structure, I would see the following files at the root of the structure:

![image](https://user-images.githubusercontent.com/8976200/58169589-664dfd00-7c91-11e9-80bd-624cc3c314d8.png)

If the file is present, Tabular Editor uses the information in the file to decide whether a simultaneous connection to a workspace database should be created.