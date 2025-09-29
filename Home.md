```m
let
    Source = Table.FromRecords({
        [Name = "John", Subject = "English"],
        [Name = "John", Subject = "Physics"],
        [Name = "John", Subject = "Maths"],
        [Name = "Mike", Subject = "Physics"],
        [Name = "Mike", Subject = "Maths"],
        [Name = "Alice", Subject = "English"]
    }),
    GroupedRows = Table.Group(Source, {"Name"}, {{"AllRows", each _, type table}}),
    CombinedSubjects = Table.AddColumn(GroupedRows, "Subjects", each Text.Combine([AllRows][Subject], ", ")),
    RemoveAllRows = Table.RemoveColumns(CombinedSubjects, {"AllRows"})
in
    RemoveAllRows
```

Here are the step-by-step instructions:

## After you've done the Group By:

1. **Add Column tab** (in the ribbon at the top) → Click **Custom Column**

2. In the **Custom Column dialog box** that appears:
   - **New column name:** Type `Subjects`
   - **Custom column formula:** Type `Text.Combine([AllRows][Subject], ", ")`
   - Click **OK**

3. **Remove the AllRows column:**
   - Right-click on the **AllRows** column header
   - Select **Remove**

That's it! You should now have just Name and Subjects columns with the combined values.

---

**Note:** Make sure in your Group By step, you named the aggregated column "AllRows" and selected "All Rows" as the operation. If you named it something else, replace `[AllRows]` in the formula with whatever name you used.