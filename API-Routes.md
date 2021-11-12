# Played Status
* POST `/gameshelves/:gameshelfId/:boardgameId`(adding boardgame to shelf --> aka: adding a played status)
* PUT `/gameshelves/:gameshelfId/:boardgameId`(changing boardgame to different shelf --> aka: changing a played status)


# Game Shelf
* POST `/gameshelves/:gameshelfId` (create new shelf)
* DELETE `/gameshelves/:gameshelfId` (delete shelf)
* DELETE `/gameshelves/:gameshelfId/:boardgameId` (delete book off shelf)