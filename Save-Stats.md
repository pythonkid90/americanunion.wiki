# POST /stats/save
This endpoint accepts POST requests only, taking a string in the format of a JSON object in the following format for each entity to edit: `"entityID entityType columnToEdit": "newDataforCell"`.

There is no limit on the cells to change in each call. Column names are `Name`, `Leader`, `Reserve`, `Reps.`, `Military`, `Land`, `Members`, and `Other` for unions, and `Name`, `Leader`, `Wealth`, `Citizens`, `Military`, `Location/Land`, `Other`, and `Background` for nations. The only acceptable entity types are `Unions` and `Nations` (capitalization does not matter). Note that `Members` also includes partial members in parentheses and `Reps.` includes the citizen to representative ratio (see website). `Background` is the hex code that is displayed on the row of the nation stats table webpage. IDs are sequential, starting from 0, in the order shown on the /stats webpage and /data/stats.json, and nations and unions do not share the same ID numbering. For the population and money-related columns, they should be in the format "$numberT" and "numberM" respectively. Floating point numbers are allowed for populations although they should not exceed two decimal places. Union members are auto-calculated so changing that column will do nothing. To create a new row, simply add all columns needed in a single request, with the ID being `newCellAfter[ID of entity you want the new row to precede]`.

Here is an example of data that could be passed to the endpoint.
```json
{
"0 Unions Name": "American Union But Better (A.U.B.B.)", 
"8 Nations Other": "See THE UCN ELECTIONS (DGD LIST). Dani Bryony is dead, but only for this API example. Don't worry, he's still alive and well as the UCN leader in reality."
} 
```