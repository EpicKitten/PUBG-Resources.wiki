# Getting Started
All request to the API are formed as Get requests and require 2 headers:
* **Authorization** - The word "Bearer" and your API key (i.e "Bearer gu7yp34etgh7982tbiuogbi83.ty778o234fg4r3f342.y78923rbyu8f24yu79") NOTE: This is a example key and will not work
* **Accept** - What the server should return to you (i.e "application/vnd.api+json" or "application/json")

## Getting data from the ``/matches/`` Endpoint
The ``/matches/`` endpoint gives you the ability to look up single matches in a [Platform-Region shard](https://github.com/EpicKitten/PUBG-Resources/wiki/API-Shards)

***

## Getting data from the ``/players/`` Endpoint
The ``/players/`` endpoint gives you the ability to look up single players or multiple players that played in a match together in a [Platform-Region shard](https://github.com/EpicKitten/PUBG-Resources/wiki/API-Shards)

***
### Example of requests and response for a single player

The player we're searching for is named **epickitten**

The AccountID of epickitten is **account.3654e255b77b409e87b10dcb086ab00d**

Epickitten usually plays matches in the **pc-na** [Platform-Region](https://github.com/EpicKitten/PUBG-Resources/wiki/API-Shards)

**Request**: 

``https://api.playbattlegrounds.com/shards/pc-na/players?filter[playerNames]=epickitten`` 

**or**

``https://api.playbattlegrounds.com/shards/pc-na/players?filter[playerIds]=account.3654e255b77b409e87b10dcb086ab00d``

**or**

``https://api.playbattlegrounds.com/shards/pc-na/players/account.3654e255b77b409e87b10dcb086ab00d``


**Response**:
```
{
    "data": [
        {
            "type": "player",
            "id": "account.3654e255b77b409e87b10dcb086ab00d",
            "attributes": {
                "createdAt": "2018-04-01T08:18:32Z",
                "name": "epickitten",
                "patchVersion": "",
                "shardId": "pc-na",
                "stats": null,
                "titleId": "bluehole-pubg",
                "updatedAt": "2018-04-03T07:25:20Z"
            },
            "relationships": {
                "assets": {
                    "data": []
                },
                "matches": {
                    "data": [
                        {
                            "type": "match",
                            "id": "a77b79af-8481-4fcb-927a-971acdf411b6"
                        },
                        {
                            "type": "match",
                            "id": "96a071c7-46bf-452b-8f92-eed22039c4a1"
                        },
                        {
                            "type": "match",
                            "id": "6be84a2d-ece1-4afc-9080-77352a543d14"
                        },
                        {
                            "type": "match",
                            "id": "bd6aae34-be05-4094-981c-083285c7e861"
                        },
                        {
                            "type": "match",
                            "id": "276f5bcb-a831-4e8c-a610-d2073692069e"
                        },
                        {
                            "type": "match",
                            "id": "f7c6791d-279f-4e60-8f70-b73b3f3b210e"
                        },
                        {
                            "type": "match",
                            "id": "35a12729-a76c-4612-97cb-d9813879514d"
                        },
                        {
                            "type": "match",
                            "id": "7c232704-e4ef-469f-ae09-608106f868aa"
                        },
                        {
                            "type": "match",
                            "id": "48ce1f08-e9cb-4a17-871f-6c5a7203ac35"
                        },
                        {
                            "type": "match",
                            "id": "5bee078e-6d11-44e4-9df9-d5e8c2fee9fa"
                        },
                        {
                            "type": "match",
                            "id": "0ef63415-7a46-4abe-a251-eadbb4d5579f"
                        },
                        {
                            "type": "match",
                            "id": "c1e079ed-4d9d-4b78-9b9c-a838760ebbca"
                        }
                    ]
                }
            },
            "links": {
                "schema": "",
                "self": "https://api.playbattlegrounds.com/shards/pc-na/players/account.3654e255b77b409e87b10dcb086ab00d"
            }
        }
    ],
    "links": {
        "self": "https://api.playbattlegrounds.com/shards/pc-na/players?filter[playerNames]=epickitten"
    },
    "meta": {}
}
```
Example of requests and response for multipe players

**Request**: 

**Response**: 

## Getting data from the ``/status/`` Endpoint