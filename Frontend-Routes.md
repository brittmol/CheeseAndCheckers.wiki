# `/login`
### Login Page
This page displays a login form.
* GET `/login`
* POST `/login`

# `/signup`
### Sign Up Page
This page displays a sign-up form.
* GET `/signup`
* POST `/signup`

# `/`
### Splash Page
This is a landing page containing a selection of board games.
* GET `/`
* GET `/boardgames`

# `/boardgames`
### Board Games Page (Home Page)
This is ????
* GET `/boardgames`
* GET `/boardgames/:boardgameid`

# `boardgames/:boardgame`
### Individual Board Game Page
This page shows an individual board game and its reviews.
* GET `boardgames/:boardgame`
* GET `/reviews/new`
* GET `/reviews/:id/edit`

# `/reviews/new`
### New Review Form
This page displays a form for making a new review to a particular board game.
* GET `/reviews/new`
* POST `/reviews/new`


# `/reviews/:id/edit`
### Review Page
This page allows a user to view the form to edit an existing review.
* GET `/reviews/:id/edit`
* POST `/reviews/:id/edit`
* GET `/reviews/:id/delete`


# `/reviews/:id/delete`
### Review Page
This page allows a user to delete an existing review.
* GET `/reviews/:id/delete`
* POST `/reviews/:id/delete`


# `/gameshelves`
### My Games
This page displays the user's saved board games, game shelves, and reviews.
* GET `/gameshelves`
* GET `/gameshelves/:gameshelfId`
-------------------------
other things we can click on this page
* GET `/boardgames/:boardgameId`
* GET `/reviews/new`
* GET `/reviews/:id/edit`

# `/gameshelves/:gameshelfId`
### Shelf Page
This page displays a particular game shelf and board games included.
* GET `/gameshelves/:gameshelfId`
* DELETE `/gameshelves/:gameshelfId` (delete shelf)
