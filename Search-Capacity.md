As part of the homepage and other pillar pages we have implemented search capabilities in order to find a game, platform, and/or character that meets your search criteria. Being able to search in a database is absolutely vital because there are far too many entries to search manually for an entry. In order to do this we are using [SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.io/en/latest/). Searchable is an extensive library that has great built-in search capabilities. It can detect 'and' and 'or' as part of the search terms and return results appropriately. We had to make a few changes to our database model in order to implement the searching capabilities including adding a search vector that indicated what columns of our models we wanted to search through. 

On the homepage, you can search for any platform, game, or character. Our algorithm will return results that contain all of the words of the search as well as results that only match one or more tags in the search. The results that are returned are the pillar type and the result itself.

On the top of every page, in addition, there is a search bar. We added it to the index.html which is the main page of our single page app. For both of these, you can specify what pillar you want to search from.

For our searching algorithm we are highlighting our results and indicating whether or not we have an 'and' or 'or' result. We are ordering by the 'and' results first and 'or' results second.



**OUTLINE SEACH ALGORITHM HERE