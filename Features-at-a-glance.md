# Features at a glance
The following article will give you a quick overview of the most important features of Tabular Editor. Click an item on the list below for additional details:

* [Load/save Model.bim files](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#loadsave-modelbim-files)
* [Connect/deploy to SSAS Tabular Databases](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#connectdeploy-to-ssas-tabular-databases)
* [Hierarchical display of model objects](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#hierarchical-display)
* [Select and edit properties of multiple objects at once](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#editing-properties)
* [Duplicate multiple objects and perform batch renamings](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#duplicate-objects-and-batch-renamings)
* [Drag and drop objects between display folders and tables](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#drag-and-drop-objects)
* [Add, edit and simulate perspectives and translations](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#working-with-perspectives-and-translations)
* [View perspectives/translations within object context](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#perspectivestranslations-within-object-context)
* [Undo/Redo support](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#undoredo-support)

## Load/save Model.bim files
Hitting CTRL+O shows an Open File dialog, which lets you select a Model.bim file to load in Tabular Editor. The file must be of Compatibility Level 1200 or newer (JSON format). CTRL+S saves any changes you make in Tabular Editor back to the file (we recommend backing up your Model.bim files before using Tabular Editor). If you want to deploy the loaded model to an Analysis Services server instance, see [Deployment](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#deployment) below.

## Connect/deploy to SSAS Tabular Databases
Hitting CTRL+SHIFT+O lets you open a Tabular Model directly from a Tabular Database that has already been deployed. Enter the server address and (optionally) provide a username and password. After hitting "OK", you will be prompted with a list of databases and the server. Select the one you want to load, and click "OK" again. 

![](https://github.com/otykier/TabularEditor/blob/master/Documentation/Connect.png)

Any time you press CTRL+S after the database has been loaded, the database will be updated with any changes you've made in Tabular Editor. Client tools (Excel, Power BI, DAX Studio, etc.) should be able to immediately view the changes in the database after this. Note that you may need to manually recalculate objects in the model, depending on the changes made, to successfully query the model.

If you want to save the connected model to a Model.bim file, choose "Save As..." from the "File" menu.

### Deployment
If you want to deploy the currently loaded model to a new database, or overwrite an existing database with the model changes (for example when loading from a Model.bim file), use the Deployment Wizard under "Model" > "Deploy...". The wizard will guide you through the deployment process, and allow you to choose which areas of the model to deploy. More information can be found [here](https://github.com/otykier/TabularEditor/wiki/Advanced-features#deployment-wizard).

## Hierarchical display
## Editing properties
## Duplicate objects and batch renamings
## Drag and drop objects
## Working with Perspectives and Translations
## Perspectives/Translations within object context
## Undo/Redo support