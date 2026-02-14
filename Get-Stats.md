# GET /data/stats.json

Takes no data, arguments, or headers, and returns a JSON file of the current nation stats. This file is read-only and is the exact same file used internally, so should update automatically with changes.

## Example
This is a possible output that this endpoint could return.

```json
{
    "last_updated": "2025-11-01",
    "Unions": {
        "American Union (A.U.)": {
            "Leader": "Representatives",
            "Reserve": 31.91,
            "Reps.": 0,
            "Military": "Extremely powerful, slightly above Jonah's military.",
            "Land": "Antarctica + Uninex (capital city).",
            "Members": [
                "Desemar",
                "Medilli",
                "Couria",
                "Jonah’s Colony",
                "Rivertopia",
                "Arjun’s Colony",
                "Colony Freezing",
                "United Cold Nation"
            ],
            "Partial Members": [
                "Cogitium 2.0",
                "The Kameropotamias",
                "Muzak Republic",
                "Great Routira",
                "Nacu",
                "Sacu"
            ],
            "Other Information": "Representatives are 1/100,000 of the combined union population. Members must follow all AUTs and entities defined by the AUTs (such as departments and representatives), and are taxed 5% monthly for the Union to give to foreign nations, spend towards the union and its nations, or put into reserve.",
            "Rep. Ratio": 100000
        },
        "Calidum Union": {
            "Leader": "John Sith",
            "Reserve": 1.02,
            "Reps.": 0,
            "Military": "Very strategic and almost Jonah-level military.",
            "Land": "None.",
            "Members": [
                "South Calidum",
                "Middle Calidum",
                "East Calidum",
                "North Calidum"
            ],
            "Partial Members": [],
            "Other Information": "Similar to Jonah’s Colony in terms of innovation, industries and government, after the Union’s territory was conquered by John Sith and split into many countries. See DGD-B CA.C21JN - WHO WE ARE and DGD-B CA.C21JU - THE CALIDUM UNION.",
            "Rep. Ratio": 50000
        },
        "Post War Arjun and Calidum  States (PWACIS)": {
            "Leader": "Arjun Thimmakondu and John Sith",
            "Reserve": 0,
            "Reps.": "N/A",
            "Military": "Uses Calidum Union military + Arjun’s Colony military for a Jonah level military.",
            "Land": "None.",
            "Members": [
                "Peninsular Island",
                "Middle Guinea",
                "Tribal Confederacy",
                "Vitamonte",
                "Sequoia",
                "Siddartha",
                "Chola Republic",
                "East Asian Democracy",
                "South Calidum",
                "Middle Calidum",
                "North Calidum",
                "East Calidum"
            ],
            "Partial Members": [
                "Routira-Bredian Democracy",
                "New Cameron Territory",
                "Great Routira"
            ],
            "Other Information": "Nations pay taxes to the nation/union that gave them independence. These nations must also supply additional financial or military aid to their parent nation/union when the nation/union requests it. Military aid amount is decided by the PWACIS, and financial aid is usually up to the nation and can be as low as $1000, but rarely, PWCAIS can force up to a 10% wealth contribution. In return, nations can choose to vote in their parent nation’s elections, and PWACIS supplies great military and financial defense to the member nations from Calidum and Arjun’s Colony.",
            "Rep. Ratio": "N/A"
        }
    },
    "Nations": {
        "Desemar": {
            "Leader": "Adrien Blevins",
            "Wealth": 12.33,
            "Citizens": 232,
            "Military": "Tiny military. Will attempt to move Japan and deliver treaties by missiles during times of war. Mainly focuses on research for the war.",
            "Location/Land": "Southwest Northern America (except Texas, California, Wyoming + panhandle), as well as Mexico and western Asian Russia.",
            "Other Information": "One of the three A.U. founders. Known for risky feats (moving Japan, spending everything on a moon mission) and massive technological advances (solar farm).",
            "Affiliation": "American Union",
            "Background Color": "#F4CCCC"
        },
        "Medilli": {
            "Leader": "Senate, People, and Court",
            "Wealth": 3.64,
            "Citizens": 64,
            "Military": "Rusty, trusty, dusty, crusty, busty, gusty, lusty, and musty military.",
            "Location/Land": "Midwest-South Northern America.",
            "Other Information": "Made from Cameron’s colony after Kye bought it. Special government structure with no leader, but instead a senate, direct voting by the people, and a court.",
            "Affiliation": "American Union",
            "Background Color": "#FF9EC9"
        },
        "Couria": {
            "Leader": "Dina Harrison",
            "Wealth": 5.89,
            "Citizens": 282,
            "Military": "Technologically and strategically advanced nonviolent sub-Calidum military.",
            "Location/Land": "Most eastern south Northern America.",
            "Other Information": "Made from Cameron’s colony after Kye bought it. Known for economic stability, having amazing business and trade cities.",
            "Affiliation": "American Union",
            "Background Color": "#B4A7D6"
        },{
    "last_updated": "2025-11-01",
    "Unions": {
        "American Union (A.U.)": {
            "Leader": "Representatives",
            "Reserve": 31.91,
            "Reps.": 0,
            "Military": "Extremely powerful, slightly above Jonah's military.",
            "Land": "Antarctica + Uninex (capital city).",
            "Members": [
                "Desemar",
                "Medilli",
                "Couria",
                "Jonah’s Colony",
                "Rivertopia",
                "Arjun’s Colony",
                "Colony Freezing",
                "United Cold Nation"
            ],
            "Partial Members": [
                "Cogitium 2.0",
                "The Kameropotamias",
                "Muzak Republic",
                "Great Routira",
                "Nacu",
                "Sacu"
            ],
            "Other Information": "Representatives are 1/100,000 of the combined union population. Members must follow all AUTs and entities defined by the AUTs (such as departments and representatives), and are taxed 5% monthly for the Union to give to foreign nations, spend towards the union and its nations, or put into reserve.",
            "Rep. Ratio": 100000
        },
        "Calidum Union": {
            "Leader": "John Sith",
            "Reserve": 1.02,
            "Reps.": 0,
            "Military": "Very strategic and almost Jonah-level military.",
            "Land": "None.",
            "Members": [
                "South Calidum",
                "Middle Calidum",
                "East Calidum",
                "North Calidum"
            ],
            "Partial Members": [],
            "Other Information": "Similar to Jonah’s Colony in terms of innovation, industries and government, after the Union’s territory was conquered by John Sith and split into many countries. See DGD-B CA.C21JN - WHO WE ARE and DGD-B CA.C21JU - THE CALIDUM UNION.",
            "Rep. Ratio": 50000
        },
        "Post War Arjun and Calidum  States (PWACIS)": {
            "Leader": "Arjun Thimmakondu and John Sith",
            "Reserve": 0,
            "Reps.": "N/A",
            "Military": "Uses Calidum Union military + Arjun’s Colony military for a Jonah level military.",
            "Land": "None.",
            "Members": [
                "Peninsular Island",
                "Middle Guinea",
                "Tribal Confederacy",
                "Vitamonte",
                "Sequoia",
                "Siddartha",
                "Chola Republic",
                "East Asian Democracy",
                "South Calidum",
                "Middle Calidum",
                "North Calidum",
                "East Calidum"
            ],
            "Partial Members": [
                "Routira-Bredian Democracy",
                "New Cameron Territory",
                "Great Routira"
            ],
            "Other Information": "Nations pay taxes to the nation/union that gave them independence. These nations must also supply additional financial or military aid to their parent nation/union when the nation/union requests it. Military aid amount is decided by the PWACIS, and financial aid is usually up to the nation and can be as low as $1000, but rarely, PWCAIS can force up to a 10% wealth contribution. In return, nations can choose to vote in their parent nation’s elections, and PWACIS supplies great military and financial defense to the member nations from Calidum and Arjun’s Colony.",
            "Rep. Ratio": "N/A"
        }
    },
    "Nations": {
        "Desemar": {
            "Leader": "Adrien Blevins",
            "Wealth": 12.33,
            "Citizens": 232,
            "Military": "Tiny military. Will attempt to move Japan and deliver treaties by missiles during times of war. Mainly focuses on research for the war.",
            "Location/Land": "Southwest Northern America (except Texas, California, Wyoming + panhandle), as well as Mexico and western Asian Russia.",
            "Other Information": "One of the three A.U. founders. Known for risky feats (moving Japan, spending everything on a moon mission) and massive technological advances (solar farm).",
            "Affiliation": "American Union",
            "Background Color": "#F4CCCC"
        },
        "Medilli": {
            "Leader": "Senate, People, and Court",
            "Wealth": 3.64,
            "Citizens": 64,
            "Military": "Rusty, trusty, dusty, crusty, busty, gusty, lusty, and musty military.",
            "Location/Land": "Midwest-South Northern America.",
            "Other Information": "Made from Cameron’s colony after Kye bought it. Special government structure with no leader, but instead a senate, direct voting by the people, and a court.",
            "Affiliation": "American Union",
            "Background Color": "#FF9EC9"
        },
        [AND SO ON]
```