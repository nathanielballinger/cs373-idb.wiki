For our database we are using [PostgreSQL](https://www.postgresql.org/) to store our data.

In order to make connection between our python application and our database, we areusing [psycopg2](http://initd.org/psycopg/)

![Source: https://www.runabove.com/images/new/2015/postgresql_1.png](https://www.runabove.com/images/new/2015/postgresql_1.png)

![Source: https://avatars1.githubusercontent.com/u/2947270?v=3&s=400](https://avatars1.githubusercontent.com/u/2947270?v=3&s=400)


Our first step in assembling the database was to pull the relevant data from the [GiantBomb API](http://www.giantbomb.com/api/). We created a simple Python script to perform GET requests on their API, parse their JSON files and store them into our database models.

Two major obstacles caused delays in our development of the database. In order to manage their server load, GiantBomb imposes a time restriction of 1 second per GET request; they also impose a restriction of 200 GET requests per resource per hour. With these restrictions, constructing the database took over an hour to complete, as we had to set a manual time 1 second time delay between each request.

The second obstacle was due to how the API was structured. The API allowed us to fetch an individual item, or a batch of items (up to a cap of 100). However, fetching with the batch filtered out certain attributes of the data model we were examining. For example, when viewing a Game by itself, the JSON has a list of all the characters that appeared in that game, but when that game is in a batch request, the API filters out that list. So in order to fully populate the list of characters that a game has, we would need to perform individual GET requests on each Game, which given the restrictions of the API would take approximately 14 hours.

