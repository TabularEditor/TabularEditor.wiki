Test your knowledge of Tabular Editor's Advanced Scripting and Dynamic LINQ filter expressions. All the questions here may be answered using just one line of code. Are you ready?

***

#### Question #1) Total number of measures
* How would you obtain the total number of measures in your model?

<details><summary><i>C# script solution</i></summary>
<pre><code>Model.AllMeasures.Count().Output();</code></pre>
<b>Explanation:</b> The <code>AllMeasures</code> property of the <code>Model</code> object is an enumeration of all measures within the model. That means we can call the usual <a href="https://docs.microsoft.com/en-us/dotnet/api/system.linq.enumerable?view=netframework-4.7.2#methods">LINQ methods</a> on it. <code>Count()</code> returns the number of elements in the enumeration as an integer, so the only thing left is to <code>Output()</code> it.<br/><br/>
</details>

<details><summary><i>Dynamic LINQ solution</i></summary>
<pre><code>:ObjectType="Measure"</code></pre>
<b>Explanation:</b> Putting the expression above into the Filter textbox, will have Tabular Editor display <i>all</i> objects whose <code>ObjectType</code> property is "Measure". The search result count at the bottom of the screen, should then tell you how many measures you have in total.<br/><br/>
</details>

***

#### Question #2) Number of measure dependencies
* How would you obtain the number of measures that depend (directly or indirectly) on the currently selected measure?

<details><summary><i>C# script solution</i></summary>
<pre><code>Selected.Measure.ReferencedBy.Deep().OfType&lt;Measure&gt;().Count().Output();</code></pre>
<b>Explanation:</b> <code>Selected.Measure</code> refers to the currently selected measure in the explorer tree. All objects that can be referenced through DAX (measures, tables, columns, KPIs) have the <code>ReferencedBy</code> property, which is a list of objects that directly reference the former. In addition, this list contains a special method <code>Deep()</code>, which recursively returns all objects that references the original object. The only thing left then, is to <code>Count()</code> the number of items in this result and <code>Output()</code> it to the screen.<br/><br/>If we wanted to display a list of these measures instead of just the count, we could write:
<pre><code>Selected.Measure.ReferencedBy.Deep().OfType<Measure>().Output();</code></pre>
or if we wanted to see <i>all</i> object references and not just measures:
<pre><code>Selected.Measure.ReferencedBy.Deep().Output();</code></pre>
</details>

<details><summary><i>Dynamic LINQ solution</i></summary>
<pre><code>:DependsOn.Deep().Any(Name="Reseller Total Sales")</code></pre>
<b>Explanation:</b> It's not possible to create a filter expression based on the current selection, so instead we consider a specific measure in this example. This expression will return all those objects who have a (direct or indirect) dependency on an object named "Reseller Total Sales". If we have ambiguous names and want to clarify that this is a measure, we can use:
<pre><code>:DependsOn.Deep().Any(DaxObjectFullName="[Reseller Total Sales]")</code></pre>
The reason we're using "DependsOn" instead of "ReferencedBy" here, is that search filter expressions are evaluated against every single object in the model. That's the opposite of what we're doing in the C# script, where we already have a handle to a specific measure and want to know which objects depend on that measure.
</details>

***

#### Question #3) List all related dimensions
* Given a fact table `'Reseller Sales'`, how do we obtain a list of all related dimension tables?

<details><summary><i>C# script solution</i></summary>
<pre><code>var t = Model.Tables["Reseller Sales"];<br/>
t.UsedInRelationships.Where(r => r.FromTable == t).Select(r => r.ToTable).Output();</code></pre>
<b>Explanation:</b> Okay, I admit, this one is a little tricky and because I used a variable to hold the given table, we end up with 2 lines of code instead of one. The naïve approach would be to simply write <code>t.RelatedTables.Output();</code>, but since the question specifically asked us to output only related <i>dimension</i> tables, we need to consider only those relationships where our given table is on the "From" side. That is the purpose of <code>t.UsedInRelationships.Where(r => r.FromTable == t)</code>. If we just wanted the list of outgoing relationships, we'd be done here, but since we want a list of the <i>tables</i> pointed to by those relationships, we need to project this list to get the `ToTable` property of each relationship. That's exactly what <code>.Select(r => r.ToTable)</code> does. Makes sense? Now check out the Dynamic LINQ solution below.<br/><br/></details>

<details><summary><i>Dynamic LINQ solution</i></summary>
<pre><code>:UsedInRelationships.Any(ToTable=current and FromTable.Name = "Reseller Sales")</code></pre>
<b>Explanation:</b> Let's read this expression from left to right, keeping in mind that this is evaluated for every object in the model. <code>UsedInRelationships</code> is a list of relationships in which the current object participates. At this point, we've ruled out anything that's not a table or a column object, as these are the only ones that have the <code>UsedInRelationships</code> property. To filter anything that's not a dimension table, we only want to consider relationships pointing <i>to</i> the current object, <i>from</i> the table in question. <code>.Any( ... )</code> evaluates to true if at least one of the relationships satisfies the condition: <code>ToTable=current and FromTable.Name = "Reseller Total Sales"</code>. The special keyword <code>current</code> refers to the current object being evaluated. As we're equating this with the <code>ToTable</code> property of the relationship, we're ruling out columns from the search result, as this property can only be of type Table. <code>FromTable.Name = ...</code> is self-explanatory.
</details>

#### Question #4) Find all objects with the words "Total" and "Amount" (in that order) in their name

![image](https://user-images.githubusercontent.com/8976200/44931220-c2dd4680-ad15-11e8-9e52-29ec07f1edb6.png)

Hint: The regular expression for that would be `Total.*Amount`

<details><summary><i>C# script solution</i></summary>
<pre><code>Model.AllMeasures.Where(m => System.Text.RegularExpressions.Regex.IsMatch(m.Name, "Total.*Amount")).Output();</code></pre>
<b>Explanation:</b> This one is actually quite annoying to do in the Advanced Script tab. Strictly speaking, we would actually have to search all the collections (Tables, AllMeasures, AllColumns, AllHierarchies, ...) and then concatenate the result, if we wanted to see them all in one view. Additionally, since the <code>System.Text.RegularExpressions</code> namespace is not in scope by default, the script is not really that typing-friendly. Check out the Dynamic LINQ solution instead.<br/><br/></details>

<details><summary><i>Dynamic LINQ solution</i></summary>
<pre><code>:Regex.IsMatch(Name, "Total.*Amount")</code></pre>
Beautiful, isn't it?
</details>

#### Question #5) Same as #4 but with a case-*in*sensitive search

<details><summary><i>C# script solution</i></summary>
<pre><code>Model.AllMeasures.Where(m => System.Text.RegularExpressions.Regex.IsMatch(m.Name, "Total.*Amount", RegexOptions.IgnoreCase)).Output();</code></pre></details>

<details><summary><i>Dynamic LINQ solution</i></summary>
<pre><code>:Regex.IsMatch(Name, "Total.*Amount", "IgnoreCase")</code></pre></details>

#### Stay tuned for more...