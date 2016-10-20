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


