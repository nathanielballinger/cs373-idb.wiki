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

**In Phase 1 we used GET requests to static JSON objects as follows**

Where 2-6 have the GET method associated with them.

There are two types of GET requests:
 
* A GET request for an entire pillar of information. Here we are using the Platform Table as an example:

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%207.06.45%20PM.png)

* A GET request for a specific entry of a pillar. Here we are using the specific Platform entry as an example:

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%207.06.59%20PM.png)

  
**In phase two we have implemented calls to our database for each API request**

        `@app.route('/api/characters/offset/<offset>')
         def api_characters_offset(offset):
	      dict_p = {}
	      target = 25*(int(offset)-1)
	      counter = 0
	      found = 1
	      for i in range (0,600000):
		  game = Character.query.get(i)
		  if game is None:
			continue
		  if counter < target:
			counter+=1
			continue
		  dict_p[game.name] = game.serialize_table()
		  if found >= 25:
			break
		  found +=1
	      return jsonify(dict_p)`

The purpose of this code is to loop through all of our entries in the database until we arrive at where the next offset will start. We had to do this manually because in the giantbomb API there were missing ID's for each pillar so 25 entries on a batch may not be +25 in an ID counter. Once we reached our starting point we found 25 results, added them to a dictionary, and returned a JSON result. Our serialize_table() function in each class takes an instance of a database entry and returns a dictionary of what we will be outputting in our pillar level table.

**For individual API calls we did the following:**

       `@app.route('/api/characters/<id>')
        def api_characters_id(id):
	    return jsonify(Character.query.get(id).serialize())`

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


