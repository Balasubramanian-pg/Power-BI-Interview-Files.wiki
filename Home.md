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


This DAX code calculates the **difference between the current salary and the previous salary** for each employee in a table visual. Let me break it down:

## Code Breakdown:

```dax
Result =  
VAR LastSalary =  
    CALCULATE(  
        [Total Salary],  
        INDEX(-1, ALLSELECTED(Employees[Name], Employees[ID]))  
    )  
RETURN  
    LastSalary - [Total Salary]
```

## Key Components:

### 1. **INDEX(-1, ALLSELECTED(Employees[Name], Employees[ID]))**
- `INDEX(-1,...)` moves **one row back** in the current context
- `ALLSELECTED(Employees[Name], Employees[ID])` creates a table of all visible names and IDs in the current visual
- This combination finds the **previous row** in the sorted table

### 2. **CALCULATE([Total Salary], ...)**
- Re-calculates the `[Total Salary]` measure in the context of the **previous row**
- This gives you the salary value from the preceding employee in the table

### 3. **LastSalary - [Total Salary]**
- Subtracts the current row's salary from the previous row's salary
- Shows the **difference** between consecutive employees' salaries

## Example Output:
If your table shows:
```
Name    | Total Salary | Result
John    | $50,000      | (blank/null - no previous row)
Mike    | $45,000      | -$5,000 (45,000 - 50,000)
Alice   | $60,000      | $15,000 (60,000 - 45,000)
```

## Important Notes:

- **Sorting Matters**: The result depends on how your table is sorted (by Name, ID, etc.)
- **First Row**: Will be blank because there's no previous row
- **Use Case**: Typically used for trend analysis, salary comparisons, or sequential differences
- **Performance**: Can be heavy on large datasets due to the INDEX function

## Alternative Approach:
If you want to compare against a specific reference (like first employee), you might use:
```dax
Difference from First = 
[Total Salary] - CALCULATE([Total Salary], FIRSTDATE(Employees[Name]))
```

This code is essentially creating a **running difference** calculation in your table visual.