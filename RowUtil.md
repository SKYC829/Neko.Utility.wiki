## RowUtil
<p id="Top">a project for get or set cell value from a datatable or datarow</p>

***
## Properties
 > None

## Methods
<details>
<summary>Unfold</summary>

 > void AddColumn(DataTable,params DataColumn[]) // Adds columns into datatable  
 >   
 > DataRow GetRow(DataTable,,int) // Returns a datarow of the specified index in a datatable  
 >   
 > DataRow GetFirstRow(DataTable) // Returns the first datarow of  datatable, will null if datatable hasn't datarow  
 >   
 > void Set(DataRow,string,object) // Sets a cell value of the specified column in a datarow, will auto add column if the specified column is not exists  
 >   
 > object Get(DataRow,string) // Gets a cell value of a specified column in datarow
</details>

## How to use it?
<details>
<summary>View CSharp Code</summary>

``` C#
        static void RowExample()
        {
            // defined a datatable
            DataTable dataTable = new DataTable();
            // adds columns to datatable
            RowUtil.AddColumn(dataTable, "ColumnA", "ColumnB", "ColumnC");
            // adds some datarow to datatable
            for (int i = 0; i < 5; i++)
            {
                DataRow row = dataTable.NewRow();
                // sets datacell's value
                RowUtil.Set(row, "ColumnA", string.Format("i'm ColumnA, i'm Line {0}", i));
                RowUtil.Set(row, "ColumnB", string.Format("i'm ColumnB, i'm Line {0}", i));
                RowUtil.Set(row, "ColumnC", string.Format("i'm ColumnC, i'm Line {0}", i));
                dataTable.Rows.Add(row);
            }
            // gets the first datarow in datatable
            DataRow fRow = RowUtil.GetFirstRow(dataTable);
            // gets ColumnA's value and print out
            var value = RowUtil.Get(fRow, "ColumnA");
            Console.WriteLine(value);
            // as same as use ObjectUtil.Get
            value = ObjectUtil.Get(fRow, "ColumnB");
            Console.WriteLine(value);
            /*
             * Console window possible output like this example:
             * i'm ColumnA, i'm Line 0
             * i'm ColumnB, i'm Line 0
             */
        }
```
</details>

[Back to Top](#Top)  
[Back to Home](https://github.com/SKYC829/Neko.Utility/wiki)