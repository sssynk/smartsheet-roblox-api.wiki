**GetRow(_sheet_ Sheet, _number_ RowNumber)**

Returns a row object.

***

**GetRowDoesExist(_sheet_ Sheet, _number_ RowNumber)**

Returns a boolean (first), and a string stating the status (second).

***

**InitializeRow(_sheet_ Sheet)**

Returns a row object. Creates a new row that you can add cells too.

***

**GetRowId(_row_ Row)**

Returns the RowId of a row object.

***

**GetRowLastEditedTime(_row_ Row)**

Returns the LastEdited time of a row object.

***

**GetRowCreatedTime(_row_ Row)**

Returns the Created time of a row object.

***

(coming soon) **UpdateCellsInRow(_sheet_ Sheet, _row_ Row, _dictionary_ Data)**

Takes a dictionary of ["ColumnId"] = "CellData"

