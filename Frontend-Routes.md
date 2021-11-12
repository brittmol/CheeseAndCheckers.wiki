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
### Board Games Page (Home Page)
This is a landing page containing a selection of board games.
* GET `/`
* GET `/:boardgame`
* POST/DELETE played status (API)


# `/:boardgame`
### Individual Board Game Page
This page shows an individual board game and its reviews.
* GET `/:boardgame`
* GET `/reviews/new`
* GET `/reviews/:id/edit`
* POST/DELETE played status (API)

# `/reviews/new`
### New Review Form
This page displays a form for making a new review to a particular board game.
* GET `/reviews/new`
* POST `/reviews/new`


# `/reviews/:id/edit`
### Review Page
This page allows a user to view the form to edit or delete an existing review.
* GET `/reviews/:id/edit`
* POST `/reviews/:id/edit`
* DELETE `/reviews/:id/edit`


# `/:username`
### My Games
This page displays the user's saved board games, game shelves, and reviews.
* GET `/:username`
* GET `/:boardgame`
* GET `/:username/:gameshelf`
* GET `/reviews/new`
* GET `/reviews/:id/edit`
* POST `/api/:username` (change played status)
* DELETE `/api/:username/:gameshelf` (delete book off shelf)

# `/:username/:gameshelf`
### Shelf Page
This page displays a particular game shelf and board games included.
* GET `/username/:gameshelf`
* POST `/api/:username/:gameshelf`(change played status)
* DELETE `/api/:username/:gameshelf` (delete book off shelf)
