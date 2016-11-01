**NOTE: Our team is hard at work to perfect our Data Models to bring the best possible experience. Stay tuned!**

In order to represent our three pillars (games, characters, platforms), we must utilize many aspects of the SQLAlchemy framework in Flask to accurately represent these relationships. There exists a many-to-many relationships between games and characters. Example: Sonic the Hedgehog is one of the many characters in the game Sonic Adventure, but Sonic also appears in multiple games. This same concept applies for games and platforms. As an example, SSX Tricky appears on multiple consoles and each console has multiple games. As above, we have used the same properties and structures to represent this relationship. 

For our "Game" pillar we have the following attributes: id, name, release_date, description, a tiny image used in the table, a medium-sized image for the specific entry, platforms, characters, aliases, and site_detail_url.

For our "Platform" pillar we have the following attributes: id, name, release_date, company, starting_price, install_base, description, online_support, abbreviations, site_detail_url, tiny_image, medium_image,and games.

For our "Character" pillar we have the following attributes: id, name, birthday, gender, deck, first_appeared_in_game, description, tiny_image, medium_image, site_detail_url, and aliases.

***Creating the database***

