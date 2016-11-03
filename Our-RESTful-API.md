We are using Flask to route the GET requests and are returning a JSON object containing the requested information. We currently have 7 `@app.route` functions:  

1. "/api/"
   This is the root get request. It simply returns a JSON file that maps our the possible GET requests that can be performed (i.e. /games/, /platforms/, /characters/)

2. "/api/games/offset/<offset>"
  This request will return a JSON file of a batch of 25 games in our database at a specified offset. The method for acquiring the batch has been outlined below. 

3. "/api/games/<id>"
   This requests returns a JSON of file the game with the given id  

4. "/api/characters/offset/<offset>"
  This request will return a JSON file of a batch of 25 characters in our database at a specified offset. The method for acquiring the batch has been outlined below.

5. "/api/characters/<id>"
   This requests returns a JSON file of the character with the given id 
 
4. "/api/platforms/offset/<offset>"
  This request will return a JSON file of a batch of 25 platforms in our database at a specified offset. The method for acquiring the batch has been outlined below.

5. "/api/platforms/<id>"
   This requests returns a JSON file of the platform with the given id   


Where 2-6 have the GET method associated with them.

There are two types of GET requests:
 
* A GET request for an entire pillar of information. Here we are using the Platform Table as an example:

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%207.06.45%20PM.png)

* A GET request for a specific entry of a pillar. Here we are using the specific Platform entry as an example:

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%207.06.59%20PM.png)

  

Our goal at Team KANCE is to provide the user with all of the information that you desire how they want it and as efficiently as possible. In order to do this, we are building a RESTful API for the client. Via an [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) GET request, they can receive a [JSON](http://www.json.org/) object containing all of the data that pertains to their favorite character, game, or platform. We are in the beginning stages of designing this API but here is a json example that you can expect in the future:
    
    `[
            {
                "name": "Sonic Adventure 2 Battle",
                "release_date": "6-15-1994,
                "characters": [
                    {
                        "name": "Sonic the hedgehog",
                        "gender": "male"
                    }, {
                        "name": "Amy Rose",
                        "gender": "female"
                    }, {
                        "name": "Myles Tails Prower",
                        "gender": "male"
                    
                    }
                ],
                "platforms": [
                    {
                        "name": "nintendo gamecube",
                        "abbreviation": "GBA",
                        "original release price": 250
                    }
                ]
                
            }
        ]`

We will be documenting our API using [Apiary](https://apiary.io/)


