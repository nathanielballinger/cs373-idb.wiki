**NOTE: Our team is hard at work to perfect our Data Models to bring you the best possible experience. Stay tuned!**

In order to represent our three pillars (games, characters, platforms), we must utilize many aspects of the SQLAlchemy framework in Flask to accurately represent these relationships. There exists a many-to-many relationships between games and characters. Example: Sonic the Hedgehog is one of the many characters in the game Sonic Adventure, but Sonic also appears in multiple games. We must utilize SQLAlchemy's ability to represent a many-to-many relationship using a table to connect these to pillars. Using the "id" values of both chacters and games as keys, we can represent this relationship between the two. This same concept applies for games and platforms. As an example, SSX Tricky appears on multiple consoles and each console has multiple games. As above, we have used the same properties and structures to represent this relationship. 

For our "Game" pillar we have the following attributes: id, name, release_date, genre, developers, rating, description, review, image, platforms, characters, aliases, and site_detail_url.

For our "Platform" pillar we have the following attributes: id, name, release_date, company, starting_price, number_units_sold, description, online_support, abbreviations, site_detail_url, and image.

For our "Character" pillar we have the following attributes: id, name, birthday, gender, deck, game_first_appeared, description, image, site_detail_url, and aliases.