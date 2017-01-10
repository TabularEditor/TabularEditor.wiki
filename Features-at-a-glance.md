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
Objects of the loaded model are shown in the Explorer Tree, on the left side of the screen. By default, visible tables of the model are shown. Below each table, you will find the measures, columns and hierarchies contained. These objects are shown in their respective display folders, similar to how end-users would see them in client tools.

![](https://raw.githubusercontent.com/otykier/TabularEditor/master/Documentation/Main%20UI.png)

Use the buttons immediately above the Explorer Tree, to toggle invisible objects, display folders, measures, columns and hierarchies, or to filter objects by name. You can rename an object by selecting it in then hitting F2. This also works for display folders. If you double-click a measure or calculated column, you may edit its [DAX expression](https://github.com/otykier/TabularEditor/wiki/Advanced-features#dax-expression-editor). Right-clicking will show a context menu, providing a range of handy shortcuts for operations such as setting visibility, perspective inclusion, adding columns to a hierarchy, etc.

## Editing properties
The Property Grid on the lower right side of the screen, shows most of the properties for the object(s) selected in the Explorer Tree. If you select multiple objects at once, the Property Grid lets you simultaneously edit properties for the selected objects. This is useful for example when setting the Format String property. Examples of properties you can set through the Property Grid:

* Name (you can rename objects directly in the Explorer Tree by hitting F2)
* Description
* Display Folder (can also be renamed directly in the Explorer Tree, also [drag/drop](https://github.com/otykier/TabularEditor/wiki/Features-at-a-glance#drag-and-drop-objects))
* Hidden (can be set for multiple objects through the right-click context menu in the Explorer Tree)
* Format String

Different properties exist, depending on what kind of object was selected.

## Duplicate objects and batch renamings
The right-click context menu in the Explorer Tree lets you duplicate measures and columns. The duplicated objects will have their names suffixed by "copy". Furthermore, you can perform batch renames by selecting multiple objects and right-clicking in the Explorer Tree.

![](https://github.com/otykier/TabularEditor/blob/master/Documentation/BatchRename.png)

You may use RegEx for your renamings, and optionally choose whether translations should be renamed as well.

## Drag and drop objects
By far the most useful feature of Tabular Editor, when working on models with many measures/columns organised in display folders. Check out the animation below:

![](https://github.com/otykier/TabularEditor/blob/master/Documentation/DragDropFolders.gif)

Notice how the display folder property of every single object below the folder is changed, when the entire folder is dragged. No more going over measures/columns one-by-one, to change the display folder structure. What you see is what you get.

(This works with translations too!)

## Working with Perspectives and Translations
## Perspectives/Translations within object context
## Undo/Redo support