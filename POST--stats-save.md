# POST /stats/save
This endpoint accepts POST requests only, taking a JSON object in the following format for each entity to edit: `"entityID entityType columnToEdit": "newDataforCell"`. In practice, this would look like:
```
{
"0 Unions Name": "American Union But Better (A.U.B.B.)", 
"8 Nations Other": "See THE UCN ELECTIONS (DGD LIST). Dani Bryony is dead, but only for this API example. Don't worry, he's still alive and well as the UCN leader in reality"
} 
```
There is no limit on the cells to change in each call. Column names are "Name", "Leader", "Reserve", "Reps.", "Military", "Land", "Members", and "Other" for unions, and "Name", "Leader", "Wealth", "Citizens", "Military", "Location/Land", and "Other" for nations. The only acceptable entity types are `Unions` and `Nations`. IDs are sequential, starting from 0, in the order shown on the /stats webpage, and nations and unions do not share the same ID numbering. For the population and money-related columns, they must be in the format "$numberT" and "numberM" respectively, floating point numbers allowed for populations although they should not exceed two decimal places.