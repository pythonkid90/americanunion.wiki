# POST /stats/new
This endpoint creates new rows in the Nations and/or Unions tables with full information.

## General Information
This endpoint takes a JSON-formatted string in the post request body in the format:
```json
{
    "[ROW ID TO INSERT NEW ROW AFTER] [TABLE NAME, CAPITALIZATION DOESN'T MATTER BUT IT HAS TO BE EITHER UNIONS OR NATIONS]" {
        "[COLUMN NAME OF NEW ROW]": "[COLUMN VALUE]"
    }
}
```

## Specific
Specific complications/formatting for each column as well as row ID information is listed in [Save Stats](https://github.com/pythonkid90/americanunion/wiki/Save-Stats), as both endpoints use the same internal function to clean and format data. However, for this endpoint, it is also worth noting a few other things. 

First of all, all columns for the table (as described in Save Stats) excluding the `Background` column must be present in each new row to create or else it will not be created and will pass silently without an error. You can create multiple new rows in the same request, as shown in the below example, using the exact same format as used for one. You may mix tables in that one new row can be from one table and another can be from the other.

## Example
This is an example of something you could pass to this endpoint in raw JSON-formatted string data.

```json
{
    "8 Nations": {
        "Name": "Bob",
        "Leader": "Donald Turnip",
        "Wealth": "The correct format is something like $1.03T, but my code should parse this okay so you can put whatever here.",
        "Citizens": "5000M",
        "Military": "BIGGEST MILITARY EVER. MURICA",
        "Location/Land": "I don't know what to put here that's funny",
        "Other": "This is America, the land of the free and the home of the expensive!",
        "Background": "#FF0000"
    },
    "9 Unions": {
        "Name": "Slop",
        "Leader": "AI Slop",
        "Reserve": "$100284.32T",
        "Reps.": "THIS WILL DO NOTHING (Rep. Ratio: 10000:1)",
        "Military": "AI-generated military",
        "Land": "AI-generated land.",
        "Members": "ChatGPT, Deepseek, Claude, Grok (Partial: Alexa)",
        "Other": "Completely AI-generated nation. I am not saying that AI is bad, but I do believe that it is being pushed too aggressively. To test this example yourself, put it in the body -> raw section of Postman and sent a POST request to americanunion-production.up.railway.app/stats/new."
    },
    "8 Unions": {
        "Name": "This will not go through and pass silently because these are the nation columns on a union row.",
        "Leader": "YOU",
        "Wealth": "ME",
        "Citizens": "YOU",
        "Military": "GEORGE W. BUSH",
        "Location/Land": "BUSH",
        "Other": "LOG",
        "Background": "Stinkn' Lincoln."
    },
}
```