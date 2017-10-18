Tabular Editor can be executed from the command-line to perform various tasks, which may be useful in Automated Build and Deployment scenarios, etc.

**Note:** Since TabularEditor.exe is a WinForms application, executing it directly from a windows command-prompt will cause the thread to return immediately to the prompt. This may cause issues in command scripts, etc. To wait for TabularEditor.exe to complete its command-line tasks, always execute it using: `start /wait TabularEditor ...`

To view the command-line options available in Tabular Editor, run the following command:

```
start /wait TabularEditor.exe /?
```
Output:
```
Tabular Editor 2.6.6489.13575
--------------------------------
Usage:

TABULAREDITOR file [-S script] [-B output] [-D server database [-L username password]
    [-O [-C [placeholder1 value1 [placeholder2 value2 [...]]]] [-P]] [-R [-M]]] [-V [-W]]
    [-A [rulefile]]

file                Full path of the Model.bim file or database.json model folder to load.
-S / -SCRIPT        Execute the specified script on the model after loading.
  script              Full path of a file containing a C# script to execute.
-B / -BUILD         Saves the model (after optional script execution) as a Model.bim file.
  output              Full path of the Model.bim file to save to.
-D / -DEPLOY        Command-line deployment
  server              Name of server to deploy to.
  database            ID of the database to deploy (create/overwrite).
-L / -LOGIN         Disables integrated security when connecting to the server. Specify:
  username            Username (must be a user with admin rights on the server)
  password            Password
-O / -OVERWRITE     Allow deploy (overwrite) of an existing database.
-C / -CONNECTIONS   Deploy (overwrite) existing data sources in the model. After the -C
                    switch, you can (optionally) specify any number of placeholder-value
                    pairs. Doing so, will replace any occurrence of the specified
                    "placeholder" in the connection strings of every data source in
                    the model, with the specified "value".
-P / -PARTITIONS    Deploy (overwrite) existing table partitions in the model.
-R / -ROLES         Deploy roles.
-M / -MEMBERS       Deploy role members.
-V / -VSTS          Output Visual Studio Team Services logging commands.
-W / -WARN          Outputs information about unprocessed objects as warnings.
-A / -ANALYZE       Runs Best Practice Analyzer and outputs the result to the console.
  rulefile            Optional path of file containing BPA rules to be analyzed. If not
                      specified, model is analyzed against global rules on the machine.
```

## Automating script changes
If you have created a script inside Tabular Editor, and you want to apply this script to a Model.bim file prior to deployment, you can use the command-line option "-S" (Script):

```
start /wait TabularEditor.exe "C:\Projects\MyModel\Model.bim" -S "C:\Projects\MyModel\MyScript.cs" -D localhost\tabular MyModel
```

This command will load the Model.bim file in Tabular Editor, apply the specified script and deploy the modified model to the "localhost\tabular" server as a new database "MyModel". Use the "-O" (Overwrite) switch if you want to overwrite an existing database on the server with the same name.

You can use the "-B" (Build) switch instead of the "-D" (Deploy) switch, to output the modified model as a new Model.bim file, instead of deploying it directly to a server. This is useful if you want to deploy the model using another deployment tool, or if you want to inspect the model in Visual Studio or Tabular Editor prior to deployment. It could also be useful for automated build scenarios, where you want to store the modified model as an artifact of the release, before deploying.

## Using placeholders in Data Source connection strings

Let's assume you have a model containing a Data Source with the following connection string:

```
Provider=SQLOLEDB.1;Data Source=%server%;Persist Security Info=False;Integrated Security=SSPI;Initial Catalog=%database%
```

During deployment, you want to assign a proper server and database name to the connection string, instead of the placeholders `%server%` and `%database%`. Tabular Editor can replace the placeholder values by using the command-line switch "-C":

```
start /wait TabularEditor.exe "C:\Projects\MyModel\Model.bim" -D localhost\tabular MyModel -C %server% localhost %database% DWH
```

The command above, will deploy the Model.bim file as a new SSAS database "MyModel" on the "localhost\tabular" SSAS instance. During deployment, any ocurrence of the placeholder `%server%` in the connection string of any data source in the model, will be replaced with the value `localhost`. Similarly, `%database%` will be replaced with `DWH`. This is useful for scenarios, where you want to deploy the same model to multiple environments that should process data from different (identical) sources.

## Integration with Visual Studio Team Services
If you want to use the Tabular Editor command-line options inside a build script executed by VSTS, you should use the "-V" switch on any TabularEditor.exe command executed by your script. This switch will cause Tabular Editor to output logging commands in a [format readable by VSTS](https://github.com/Microsoft/vsts-tasks/blob/master/docs/authoring/commands.md). This allows VSTS to react properly to errors, etc.

When performing deployment through the command-line, information about unprocessed objects will be outputtet to the prompt. In automated deployment scenarios, you may want your build agent to react to situations where objects become unprocessed, for example when adding new columns, changing the DAX expression of a calculated table, etc. In this case, you can use the "-W" switch in addition to the "-V" switch mentioned above, to output this information as warnings. Doing so, will cause the deployment to return the "SucceededWithIssues" status to VSTS, after deployment is completed. The figure below shows what such a build looks like in VSTS:

```
start /wait TabularEditor.exe "C:\Projects\MyModel\Model.bim" -D ssasserver databasename -O -C -P -V -W
```

![image](https://user-images.githubusercontent.com/8976200/27128146-bc044356-50fd-11e7-9a67-b893fc48ea50.png)

If the deployment fails for any reason, Tabular Editor returns the "Failed" status to VSTS, regardless of whether or not you are using the "-W" switch.