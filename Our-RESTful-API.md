For our Back End we are using [Flask](http://flask.pocoo.org/) in conjunction with SQLAlchemy. For phase 1 we are using Flask to route the GET requests the API and returning a JSON object containing the requested information. We currently have 7 `@app.route` functions:  

1. "/"  

2. "/getGameTable/"  

3. "/getPlatformTable/"  

4. "/getCharacterTable/"  

5. "/getGame/"  

6. "/getCharacter/"  

7. "/getPlatform/"  


Where 2-6 have the GET method associated with them.

There are two types of GET requests:
 
* A GET request for an entire pillar of information. Here we are using the Platform Table as an example:

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%207.06.45%20PM.png)

* A GET request for a specific entry of a pillar. Here we are using the specific Platform entry as an example:

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%207.06.59%20PM.png)  

At the end of phase one, we can say that almost all of our work is being done in the front end with the back end only housing the DB Models and the app routing.

**NOTE: Our team is hard at work to bring the [RESTful API](http://searchcloudstorage.techtarget.com/definition/RESTful-API) to life. Stay tuned!**

Our goal at Team KANCE is to provide you will all of the information that you desire how you want it and as efficiently as possible. In order to do this, we are building a RESTful API for you, the client. Via an [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) GET request, you can receive a [JSON](http://www.json.org/) object containing all of the data that pertains to your favorite character, game, or platform. We are in the beginning stages of designing this API but here is a json example that you can expect in the future:
    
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


