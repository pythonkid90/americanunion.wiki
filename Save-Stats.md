# POST /stats/save
This endpoint accepts POST requests only, taking a string in the format of a JSON object in the following format for each entity to edit: `"entityID entityType columnToEdit": "newDataforCell"`. It can both update cells and create new rows.

## General Info
There is no limit on the cells to change in each call.

### IDs
IDs are sequential, starting from 0, in the order shown on the /stats webpage and /data/stats.json, and nations and unions do not share the same ID numbering. To create a new row, simply add all columns of the row in a single request, with the ID being `newCellAfter[ID OF ENTITY THE NEW ROW WILL PRECEDE]`. 

### Columns
Allowed column names are `Name`, `Leader`, `Reserve`, `Reps.`, `Rep. Ratio`, `Military`, `Land`, `Members`, `Partial Members` and `Other` for unions, and `Name`, `Leader`, `Wealth`, `Citizens`, `Military`, `Location/Land`, `Other`, and `Background` for nations.

### Entity Types
The only acceptable entity types are `Unions` and `Nations`. Both columns and entity types are case insensitive.

## Specific 
Many columns do not accept simple plain text and instead have an established format, although it should be cleaned by the backend so that invalid data does not return an error. Below is a list of the specific formats for each column. Leading and trailing whitespace is always stripped.

### Name
Can be plain text, but all quotes will be converted to straight quotes. Should be title case, although this is not enforced.

### Leader
Should be title case, although this is not enforced.

### Reserve, Wealth
Both of these columns must be in the format `$numberT` or simply `number`, where `number` is a 2-decimal float representing the liquid assets reserve amount of the entity in trillions. Decimal count is not enforced.

### Reps.
It is always a whole number (integer) separated by commas every 3 digits. However, editing this number will do nothing as it is auto-calculated from the members. This column is still useful though as `Rep. Ratio` can be modified by `Reps.` by passing the ratio at the end of the new data in the format `(Citizen to Rep Ratio: [REP. RATIO]:1)`. It is also allowed to  set the "1" in the ratio to another number, although it will immediately be converted to the closest `:1` ratio for consistency across unions, readability, and also that the ratio only stores one number.

### Rep. Ratio
Takes a whole number, not comma-separated. Used to calculate `Reps.` by dividing the total member population by the ratio.

### Citizens
Takes a whole number. Must be in the format `numberM` or simply `number`, where `number` is representing the number of citizens of the nation.

### Military, Land, Location/Land, Other
Plain text with leading and trailing whitespace stripped.

### Members
A comma-space separated list of the nation names of the members, from which representatives will be calculated from. Will automatically update nation names when they are changed. At the end of the new data for this column, `Partial Members` can be modified by putting `(Partial: [COMMA-SPACE-SEPARATED LIST OF PARTIAL MEMBER NAMES])`.

### Partial Members
A comma-space separated list of the nation names of the partial members, which will not affect representatives.

### Background
The hex code that is displayed on the row of the nation stats table webpage. Does not include the # symbol, although it will be cleaned.

## Examples
Here is an example of data that could be passed to the endpoint.

```json
{
"0 Unions Name": "American Union But Better (A.U.B.B.)", 
"0 Unions Reps.": "thispartdoesn'tmatter (Rep Ratio: 100000:1)", 
"0 Unions Members.": "Desemar, Medilli, AMERICA NATION (Partial)", 
"8 Nations Other": "See THE UCN ELECTIONS (DGD LIST). Dani Bryony is dead, but only for this API example. Don't worry, he's still alive and well as the UCN leader in reality."
"newCellAfter8 Nations Name": "AMERICA NATION",
"newCellAfter8 Nations Leader": "Donald Turnip",
"newCellAfter8 Nations Wealth": "The correct format is something like $1.03T, but my code should parse this okay so you can put whatever here.",
"newCellAfter8 Nations Citizens": "5000M",
"newCellAfter8 Nations Military": "BIGGEST MILITARY EVER. MURICA",
"newCellAfter8 Nations Location/Land": "I don't know what to put here that's funny",
"newCellAfter8 Nations Other": "This is America, the land of the free and the home of the expensive!",
"newCellAfter8 Nations Background": "#FF0000"
}
```