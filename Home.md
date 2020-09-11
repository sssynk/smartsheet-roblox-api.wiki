Welcome to the smartsheet-roblox-api wiki!

To get started, read the README or go to this link: https://github.com/TheJSTeam/smartsheet-roblox-api/wiki/Set-Up


***


# Try your first function

**To initialize the API, one must use the following code.**

`local smartsheet = require(game.ServerScriptService.Smartsheet.Main)`

**To grab your sheet, use the following function.**

`smartsheet:GetSheetFromId("xxxxxxxxxxxxxxxx", false)` - Replace the string with your SheetId, and keep the boolean false for right now.

**You will want to save the function above in a variable.**

`local sheet = smartsheet:GetSheetFromId("xxxxxxxxxxxxxxxx", false)`

**Now, we have to get a row and column from the sheet. We will use the following function stored in a variable to initialize a row.**

`local row = smartsheet:InitializeRow(sheet)` - Replace sheet with the sheet variable from the function above.

`local column = smartsheet:GetColumn(sheet, "Primary Column")`- Replace sheet with the sheet variable from the function above. Replace "Primary Column" with the column name.

**Now that we have a row and a column, we can update a cell.**

`smartsheet:UpdateCell(sheet, column, row, "It worked!")` - Replace sheet with the sheet variable, replace column with the column variable, replace row with the row variable, and replace "It worked!" with the data to add to the cell.

**There you go! You have now made your first program with the smartsheet-roblox api.**

