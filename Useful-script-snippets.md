Here's a collection of small script snippets to get you started using the [Advanced Scripting functionality](https://github.com/otykier/TabularEditor/wiki/Advanced-Scripting) of Tabular Editor. Many of these scripts are useful to save as [Custom Actions](https://github.com/otykier/TabularEditor/wiki/Custom-Actions), so that you can easily reuse them from the context menu.

#### Create measure from columns
```csharp
// Create a SUM measure for all currently selected columns and hides the column.
foreach(var c in Selected.Columns)
{
    c.Table.AddMeasure(
        "Sum of " + c.Name,                    // Name
        "SUM(" + c.DaxObjectFullName + ")",    // DAX expression
        c.DisplayFolder                        // Display Folder
    );
    c.IsHidden = true;
}
```
This snippet uses the `<Table>.AddMeasure(<name>, <expression>, <displayFolder>)` function to create a new measure on the table.

#### Generate Time Intelligence measures
First, create custom actions for individual Time Intelligence aggregations. For example:
```csharp
// Creates a TOTALYTD measure for every selected measure.
foreach(var m in Selected.Measures) {
    m.Table.AddMeasure(
        m.Name + " YTD",                                       // Name
        "TOTALYTD(" + m.DaxObjectName + ", 'Date'[Date])",     // DAX expression
        m.DisplayFolder                                        // Display Folder
    );
}
```
Save this as a Custom Action called "Time Intelligence\Create YTD measure" that applies to measures. Create similar actions for MTD, LY, and whatever else you need. Then, create the following as a new action:

```csharp
// Invoke all Time Intelligence Custom Actions:
CustomAction(@"Time Intelligence\Create YTD measure");
CustomAction(@"Time Intelligence\Create MTD measure");
CustomAction(@"Time Intelligence\Create LY measure");
```
This illustrates how you can execute one (or more) Custom Actions from within another action (beware of circular references - that will cause Tabular Editor to crash). Save this as a new Custom Action "Time Intelligence\All of the above", and you will have an easy way to generate all your Time Intelligence measures with a single click.