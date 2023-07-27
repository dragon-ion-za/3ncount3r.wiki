# Installation
The easiest way to get the app up and running is to download the repo and run the docker compose file in `deployment/local`.

## Changing ports
The ports can be changed in the docker compose file, and then updated in the various configs found in `deployment/local/configs`.

# Adding Player Characters
Player characters can be added to the app by calling the API, default URL would be `localhost:5002/v1/characters`, with the below request payload as an example:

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