# POST /stats/save
This endpoint accepts POST requests only, taking a string in the format of a JSON object in the following format for each entity to edit: `"entityID entityType columnToEdit": "newDataforCell"`.

## General Info
There is no limit on the cells to change in each call. Column names are `Name`, `Leader`, `Reserve`, `Reps.`, `Rep. Ratio`, `Military`, `Land`, `Members`, `Partial Members` and `Other` for unions, and `Name`, `Leader`, `Wealth`, `Citizens`, `Military`, `Location/Land`, `Other`, and `Background` for nations. The only acceptable entity types are `Unions` and `Nations` (capitalization does not matter).

### IDs
IDs are sequential, starting from 0, in the order shown on the /stats webpage and /data/stats.json, and nations and unions do not share the same ID numbering. To create a new row, simply add all columns needed in a single request, with the ID being `newCellAfter[ID of entity you want the new row to precede]`.

## Specific 
Despite being separate columns, `Rep. Ratio` can be modified by `Reps.` by passing the ratio at the end of the new data in the format " (Rep Ratio ([REP. RATIO]:1)". Similarly, `Partial Members` can be modified through `Members` by putting " (Partial: [COMMA-SPACE-SEPARATED LIST OF PARTIAL MEMBER NAMES])"

For the population and money-related columns, they should be in the format "$numberT" and "numberM" respectively, although they should be cleaned by the backend. Floating point numbers are allowed for populations although they should not exceed two decimal places. Union members are auto-calculated so changing that column will do nothing. `Rep. Ratio` is a single whole number that determines how many people get one representative for a union. `Reps.` should also be a whole number. `Members` is a comma-space separated list of the nation names of the members, from which representatives will be calculated from. This column will automatically update nation names if you change them. The rest of the columns can be any form of text. `Background` is the hex code that is displayed on the row of the nation stats table webpage.

Here is an example of data that could be passed to the endpoint.
```json
{
"0 Unions Name": "American Union But Better (A.U.B.B.)", 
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