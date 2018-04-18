As of release [2.7.1](https://github.com/otykier/TabularEditor/releases/tag/2.7.1), Tabular Editor provides a neat new feature to help you navigate large and complex models.

The filter textbox now supports the [Dynamic LINQ](https://github.com/kahanu/System.Linq.Dynamic/wiki/Dynamic-Expressions) syntax, which as the same syntax used to create [Best Practice Rules](https://github.com/otykier/TabularEditor/wiki/Best-Practice-Analyzer).

To enable Dynamic LINQ mode in the filter box, simply put a `:` colon in front of your search string. For example, to view all objects whose name end with "Key" (case-sensitive), write...

```
:Name.EndsWith("Key")
```

...and hit [Enter]. The Explorer Tree will then immediately switch to a list view displaying the results:

![image](https://user-images.githubusercontent.com/8976200/38958069-70714644-435c-11e8-945b-7f7cfac4b8ed.png)

You can make the search string as complex as you like:

```
:ObjectType="Measure" and (IsHidden or Table.IsHidden) and ReferencedBy.Count=0
````
(This will display all hidden measures in the model that are not referenced by anything else).

When using the new navigate feature in 2.7.1 (Alt+Left/Right arrow), you will be able to navigate back and forth through your search history.