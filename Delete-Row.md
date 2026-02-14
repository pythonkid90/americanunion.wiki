# DELETE /stats/delete/<entity_type>/<row_id>
This endpoint only takes delete requests. Data is passed to the request through the URL, which has 2 "variables" to change, `entity_type` and `row_id`.

## General Information
Entity type is the same as the entity type used for /stats/save, being either `Unions` or `Nations`, case insensitive. `row_id` is the ID of the row to delete. IDs start from 0, are in the order shown in `/data/stats.json` and `/stats`, are separate for both entity types. Input the entity type (unions or nations) and the row ID (in the order shown on the nation stats website), and send a delete request to the resulting endpoint.

## Example
This is an example of an HTTP request to be sent: `DELETE /stats/delete/Unions/0`, which will delete the first (index 0) union in the nation stats.