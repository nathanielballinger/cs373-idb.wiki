**This page is only relevant to IDB1. Please refer to our tab on database models for updated information**

Our data is being pulled from the [Giant Bomb API](http://www.giantbomb.com/api/documentation#toc-0-5). The Giant Bomb API is a RESTful API that responds to HTTP GET requests. They have a very wide variety of information over lots of video game related topics so we were able to get creative with our pillar selection. We ended up choosing the pillars that we did because we thought it would be interesting, useful, and different than any other group's topics. To get an API key we made an account and made an agreement to credit them in the work that we do. Once we had this key we were able to generate our JSON files by simply creating a variable in a .py file and executing [curl](https://curl.haxx.se/) commands on the command line to generate the JSON files. In order to acquire each JSON file we simply changed the URL of the game/platform/character we were trying to access. 

**Code snippet to generate JSON files**

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%205.30.16%20PM.png)

The API key is stored as a variable (not shown). In order to figure out which pillars and categories we decided from [here](http://www.giantbomb.com/api/documentation#toc-0-5). We repeated a similar process for characters and platforms. 

After a few [Visual Studio](https://www.visualstudio.com/) commands to pretty up the code, our JSON files looked as such:

**Our JSON files from our GET Requests**

![GitHub](https://github.com/nathanielballinger/cs373f-idb/blob/dev/app/static/img/Screen%20Shot%202016-10-19%20at%205.52.27%20PM.png)

This is only a small portion of the JSON snippet for a single game, but the rest can be inferred from above. 

With this data we can parse the JSON file to acquire the parts that we need and insert them into the HTML Web Page.

