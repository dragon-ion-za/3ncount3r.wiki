# Overview
While the app allows for most of the DM actions required for encounters, setting up parties and player characters will need to be done via the API for now.

The default base URL would be `localhost:5002/`.
Note, that there isn't any data validation done against characters so you could technically capture anything. This could make your life difficult once the charact3r app is created.

# Adding Player Characters
Player characters can be added to the app by calling the character endpoint, POST `v1/characters`, with the below request payload as an example:

```
{
    "name": "Joe, The Programmer",
    "size": [
        "M"
    ],
    "level": 1,
    "race": "Human",
    "classes": [
        {
            "name": "Full Stack Engineer",
            "level": 1
        }
    ],
    "hitpointMax": 10,
    "hitpointCurrent": 10,
    "hitpointTemporary": 0,
    "walkingSpeed": 30,
    "attributeStr": 8,
    "attributeDex": 10,
    "attributeCon": 12,
    "attributeInt": 18,
    "attributeWis": 15,
    "attributeCha": 6,
    "skillProficiencies": [
        "deception",
        "perception"
    ],
    "savingThrowProficiencies": [
        "int",
        "wis"
    ],
    "passivePerception": 11,
    "languages": [
        "common",
        "c#",
        "javascript"
    ],
    "trait": [],
    "action": [],
    "equipment": [
        {
            "name": "Arrows,+1",
            "byoapiId": ""
        },
        {
            "name": "Wand of Magic Detection",
            "byoapiId": ""
        },
        {
            "name": "Arrows",
            "byoapiId": ""
        },
        {
            "name": "Crossbow, light",
            "byoapiId": ""
        },
        {
            "name": "Dagger",
            "byoapiId": ""
        },
        {
            "name": "Grappling Hook",
            "byoapiId": ""
        },
        {
            "name": "Hammer, sledge",
            "byoapiId": ""
        },
        {
            "name": "Studded Leather",
            "byoapiId": ""
        },
        {
            "name": "Thieve's Tools",
            "byoapiId": ""
        }
    ],
    "inventory": []
}
```

# Adding a Party
Parties can be created by calling the party endpoint, POST `v1/parties`, with the below payload as an example. Character IDs will be required which can be retrieved from the character list endpoint, GET `v1/characters`.

```
{
    "name": "Disaster Party",
    "characterIds": [
        "Joe.5419",
        "Sam.1424",
        "Otgar.2276",
        "Thorst.3283"
    ]
}
```