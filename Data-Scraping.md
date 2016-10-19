Our data is being pulled from the [Giant Bomb API](http://www.giantbomb.com/api/documentation#toc-0-5). The Giant Bomb API is a RESTful API that responds to HTTP GET requests. To get an API key we made an account and made an agreement to credit them in the work that we do. Once we had this key we were able to generate our JSON files by simply creating a variable in a .py file and executed [curl](https://curl.haxx.se/) commands on the command line to generate the JSON files. In order to acquire each JSON file we simply changed the URL of the game/platform/character we were trying to access. 

**Code snippet to generate JSON files**

[[dev/static/img/Screen Shot 2016-10-19 at 5.30.16 PM.png]]

