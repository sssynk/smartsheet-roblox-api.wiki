**GetCellData(_row_ Row, _column_ Column)**

Returns the value of a cell.

***

**UpdateCell(_sheet_ Sheet, _column_ Column, _row_ Row, _string,number,bool_ Data)**

Updates the value of a cell with Data.
Please see below for more information.

***

# Cell Information

**Currently, the API only supports cells that have String Values and cells that have Dropdown Boxes.**
If `UpdateCell()` returns a `Aborting UpdateCell Function, Row does not contain the required artifacts.` error, make sure you got the row correctly using `GetRow()`, and make sure that the row exists using `GetRowDoesExist()`. If you get the `The requested row couldn't be found! Make sure the row exists first!` error, make sure the row exists using `GetRowDoesExist()`, or try `InitializeRow()` and save it in a variable, and use that variable as your row instead.