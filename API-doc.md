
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


    [
        {
            "MatchNo": 1,
            "HomeTeam": "Aston Villa",
            "AwayTeam": "West Ham",
            "HomeWin": 39,
            "Draw": 29,
            "AwayWin": 32
        },
        {
            "MatchNo": 2,
            "HomeTeam": "Bournemouth",
            "AwayTeam": "Crystal Palace",
            "HomeWin": 38,
            "Draw": 28,
            "AwayWin": 34
        },
        {
            "MatchNo": 3,
            "HomeTeam": "Chelsea",
            "AwayTeam": "Watford",
            "HomeWin": 61,
            "Draw": 20,
            "AwayWin": 19
        },
        {
            "MatchNo": 4,
            "HomeTeam": "Liverpool",
            "AwayTeam": "Leicester",
            "HomeWin": 39,
            "Draw": 29,
            "AwayWin": 32
        },
        {
            "MatchNo": 5,
            "HomeTeam": "Man City",
            "AwayTeam": "Sunderland",
            "HomeWin": 73,
            "Draw": 15,
            "AwayWin": 12
        },
        {
            "MatchNo": 6,
            "HomeTeam": "Swansea",
            "AwayTeam": "West Brom",
            "HomeWin": 43,
            "Draw": 30,
            "AwayWin": 27
        },
        {
            "MatchNo": 7,
            "HomeTeam": "Tottenham",
            "AwayTeam": "Norwich",
            "HomeWin": 64,
            "Draw": 20,
            "AwayWin": 16
        },
        {
            "MatchNo": 8,
            "HomeTeam": "Blackburn",
            "AwayTeam": "Middlesbrough",
            "HomeWin": 27,
            "Draw": 29,
            "AwayWin": 44
        },
        {
            "MatchNo": 9,
            "HomeTeam": "Derby",
            "AwayTeam": "Fulham",
            "HomeWin": 66,
            "Draw": 18,
            "AwayWin": 16
        },
        {
            "MatchNo": 10,
            "HomeTeam": "Hull",
            "AwayTeam": "Burnley",
            "HomeWin": 48,
            "Draw": 28,
            "AwayWin": 24
        },
        {
            "MatchNo": 11,
            "HomeTeam": "Ipswich",
            "AwayTeam": "QPR",
            "HomeWin": 44,
            "Draw": 30,
            "AwayWin": 26
        },
        {
            "MatchNo": 12,
            "HomeTeam": "Milton Keynes Dons",
            "AwayTeam": "Cardiff",
            "HomeWin": 34,
            "Draw": 27,
            "AwayWin": 39
        },
        {
            "MatchNo": 13,
            "HomeTeam": "Sheffield Weds",
            "AwayTeam": "Birmingham",
            "HomeWin": 50,
            "Draw": 29,
            "AwayWin": 21
        }
    ]
