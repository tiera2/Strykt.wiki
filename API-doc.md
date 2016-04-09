
### List matches
List all matches

    GET /api/matches

List matches for a specific team(s). If two teams are specified, matches between the teams are returned.

    GET /api/matches/{Team1},{Team2]

**Example request URI**

http://webserver/api/matches/Crystal Palace,Norwich

http://webserver/api/matches/Liverpool?limit=10


**Request query parameters**

limit - maximum matches to return

**Available response represantations**

200 

Example

    [
    {
        "Date": "2015-12-21",
        "League": "E0",
        "Season": "1516",
        "HomeTeam": "Arsenal",
        "AwayTeam": "Man City",
        "HomeGoals": 2,
        "AwayGoals": 1,
        "Winner": "Arsenal"
    },
    {
        "Date": "2015-12-20",
        "League": "E0",
        "Season": "1516",
        "HomeTeam": "Swansea",
        "AwayTeam": "West Ham",
        "HomeGoals": 0,
        "AwayGoals": 0,
        "Winner": "Draw"
    }
    ]


### List stryktipskuponger
List stryktipskupong

    GET /api/stryktipset

**Example request URI**

http://webserver/api/stryktipset

**Available response represantations**

200 

Example


    

    {
        "matches":
        {
            "match":
            [
                {
                    "Id": 1,
                    "HomeTeam": "Aston Villa",
                    "AwayTeam": "Bournemouth",
                    "HomeWin": 27,
                    "Draw": 25,
                    "AwayWin": 48
                },
                {
                    "Id": 2,
                    "HomeTeam": "Crystal Palace",
                    "AwayTeam": "Norwich",
                    "HomeWin": 51,
                    "Draw": 29,
                    "AwayWin": 20
                },
                {
                    "Id": 3,
                    "HomeTeam": "Southampt",
                    "AwayTeam": "Newcastle",
                    "HomeWin": 72,
                    "Draw": 15,
                    "AwayWin": 13
                },
                {
                    "Id": 4,
                    "HomeTeam": "Swansea",
                    "AwayTeam": "Chelsea",
                    "HomeWin": 17,
                    "Draw": 23,
                    "AwayWin": 60
                },
                {
                    "Id": 5,
                    "HomeTeam": "Watford",
                    "AwayTeam": "Everton",
                    "HomeWin": 23,
                    "Draw": 30,
                    "AwayWin": 47
                },
                {
                    "Id": 6,
                    "HomeTeam": "Brist.C",
                    "AwayTeam": "Sheffield Weds",
                    "HomeWin": 23,
                    "Draw": 26,
                    "AwayWin": 51
                },
                {
                    "Id": 7,
                    "HomeTeam": "Fulham",
                    "AwayTeam": "Cardiff",
                    "HomeWin": 39,
                    "Draw": 29,
                    "AwayWin": 32
                },
                {
                    "Id": 8,
                    "HomeTeam": "Huddersf.",
                    "AwayTeam": "Hull",
                    "HomeWin": 22,
                    "Draw": 25,
                    "AwayWin": 53
                },
                {
                    "Id": 9,
                    "HomeTeam": "Middlesbrough",
                    "AwayTeam": "Preston",
                    "HomeWin": 80,
                    "Draw": 13,
                    "AwayWin": 7
                },
                {
                    "Id": 10,
                    "HomeTeam": "QPR",
                    "AwayTeam": "Charlton",
                    "HomeWin": 61,
                    "Draw": 22,
                    "AwayWin": 17
                },
                {
                    "Id": 11,
                    "HomeTeam": "Reading",
                    "AwayTeam": "Birmingham",
                    "HomeWin": 56,
                    "Draw": 25,
                    "AwayWin": 19
                },
                {
                    "Id": 12,
                    "HomeTeam": "Wolverh.",
                    "AwayTeam": "Blackburn",
                    "HomeWin": 53,
                    "Draw": 27,
                    "AwayWin": 20
                },
                {
                    "Id": 13,
                    "HomeTeam": "Häcken",
                    "AwayTeam": "Norrköp",
                    "HomeWin": 39,
                    "Draw": 28,
                    "AwayWin": 33
                }
            ]
        }
    }


