Tabular Editor can be executed from the command-line to perform various tasks, which may be useful in Automated Build and Deployment scenarios, etc.

**Note:** Since TabularEditor.exe is a WinForms application, executing it directly from a windows command-prompt will cause the thread to return immediately to the prompt. This may cause issues in command scripts, etc. To wait for TabularEditor.exe to complete its command-line tasks, always execute it using: `start /wait TabularEditor ...`

To view the command-line options available in Tabular Editor, run the following command:

```
start /wait TabularEditor.exe /?
```
Output:
```
Tabular Editor 2.3.6369.27481
--------------------------------
Usage:

TABULAREDITOR file [-S script] [-B output] [-D server database [-L username password]
    [-O [-C [placeholder1 value1 [placeholder2 value2 [...]]]] [-P]] [-R [-M]]] [-V] [-W]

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
```