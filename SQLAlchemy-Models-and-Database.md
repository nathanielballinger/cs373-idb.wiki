
In order to represent our three pillars (games, characters, platforms), we must utilize many aspects of the SQLAlchemy framework in Flask to accurately represent these relationships. There exists a many-to-many relationships between games and characters. Example: Sonic the Hedgehog is one of the many characters in the game Sonic Adventure, but Sonic also appears in multiple games. This same concept applies for games and platforms. As an example, SSX Tricky appears on multiple consoles and each console has multiple games. As above, we have used the same properties and structures to represent this relationship. 

For our "Game" pillar we have the following attributes: id, name, release_date, description, a tiny image used in the table, a medium-sized image for the specific entry, platforms, characters, aliases, and site_detail_url.

For our "Platform" pillar we have the following attributes: id, name, release_date, company, starting_price, install_base, description, online_support, abbreviations, site_detail_url, tiny_image, medium_image,and games.

For our "Character" pillar we have the following attributes: id, name, birthday, gender, deck, first_appeared_in_game, description, tiny_image, medium_image, site_detail_url, and aliases.

***Creating the database***

In order to create our database we followed these steps:

* We installed postgreSQL on our local machines and created a database at location postgresql://localhost/swe

* We pulled our data from the RestAPI, giantbomb.com. To do this we needed to create an account, get an API, and make calls to their API. Their API can deliver in batches of 100 games, 100 platforms, or 100 characters at a time. We created a list of all of the URLs for the batch GET requests for games, platforms, and characters into three separate lists, one for each pillar. For characters, for some reason, the 26th GET request let to a broken page so we needed to skip this request.

* Once we created this list, it was now time to make all of the GET requests and save our data into the database. We needed to make a [User-Agent](https://en.wikipedia.org/wiki/User_agent) header in order to have a valid request. We iterated through each element of the pillar list, where each element is a URL to the API for a batch of 100 instances of our pillar. For each game in this batch we first did some error checking to make sure we wouldn't index any NoneType objects. We then created a new Game entry and added it to the database. In between each batch we slept for 1 second, as per GiantBomb's request.

* We now repeat the process for platforms and games.

* In order to link platforms, games, and characters we did the following: We created an array the size of the number of platforms in the database (164). We then iterated through every game in our database. For each game, we added to our platform array the Game ID in the index of the Platform ID, delimited by a '.'. We repeated the process for characters and games. Characters have an attribute 'first_appeared_in_game' so for each game we added characters that made their first appearance in that game.

* Once we created the Database models we ran createBD.py to create the models. This process took about an hour. 

* In order to have our API be able to deliver JSON files of an instance a database model we needed to create a serialize method to serialize our data so that jsonify could properly return a JSON for the front end to use.

* First we call a method named model_to_dict that takes an instance of our database model and runs a json dump on all attributes in our model that aren't metadata and don't begin with '_' (E.g. __init__ or __repr__ or and private variables). We also created a loop to parse our games and platforms strings (because they are currently delimited with a '.'). Once we have the data serialized, it can be passed off to the API to deliver it to the front end.

* We also created a method call serialize_table() which returns only the columns that are relevant to the table level description for each pillar.

* When you want to first create or update all of the database models use the commands:
     `db.drop_all()`
  and
     `db.create_all()`
  to start fresh with your database. However, if you do not want to start from scratch you can comment out these statements and comment out any code that you wish to not run again and add code that makes any small modifications.

