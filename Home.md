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

**Note:** Make sure in your Group By step, you named the aggregated column "AllRows" and selected "All Rows" as the operation. If you named it something else, replace `[AllRows]` in the formula with whatever name you used.

This DAX measure calculates the **difference between the first employee's salary and each employee's salary** in the current filter context.

## Breaking it down:

### VAR FirstSalary = ...
This variable captures the salary of the **first employee** in the filtered list.

### CALCULATE([Total Salary], INDEX(1, ALLSELECTED(...)))
- **INDEX(1, ...)** - Gets the first row from the specified columns
- **ALLSELECTED(Employees[Name], Employees[ID])** - Returns all the Name and ID combinations that are currently visible/selected in the visual (respects slicers and filters but ignores row context)
- **CALCULATE** - Evaluates `[Total Salary]` for that first employee

### RETURN FirstSalary - [Total Salary]
Subtracts each employee's salary from the first employee's salary.

## Example:

If you have employees sorted by Name:
- Alice: $50,000
- Bob: $60,000  
- Charlie: $70,000

The measure would show:
- Alice: $0 (50,000 - 50,000)
- Bob: -$10,000 (50,000 - 60,000)
- Charlie: -$20,000 (50,000 - 70,000)

## Use case:
This is useful for **comparing everyone to a baseline** (the first person in your filtered/sorted view), showing how much more or less each employee earns compared to that reference point.