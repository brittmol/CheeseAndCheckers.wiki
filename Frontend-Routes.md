# `/login`
### Login Page
This page displays a Login form
* GET `/login`
* POST `/login`

# `/signup`
### Sign Up Page
This page displays a Sign up form
* GET `/signup`
* POST `/signup`

# `/`
### Board Games Page (Home Page)
this page is our landing page containing a selection of board games
* GET `/`
* GET `/:boardgame`
* POST/DELETE played status (api)


# `/:boardgame`
### Individual Board Game Page
This page will show an individual board game and its reviews
* GET `/:boardgame`
* GET `/reviews/new`
* GET `/reviews/:id/edit`
* POST/DELETE played status (api)

# `/reviews/new`
### New Review Form
This page will show a form for making a new review to a certain board game
* GET `/reviews/new`
* POST `/reviews/new`


# `/reviews/:id/edit`
### Review Page
This page will allow us to edit the form for an existing review
* GET `/reviews/:id/edit`
* POST `/reviews/:id/edit`
* DELETE `/reviews/:id/edit`


# `/:username`
### My Games
This page will show the users profile page with reviews and their saved board games
* GET `/:username`
* GET `/:boardgame`
* GET `/:username/:gameshelf`
* GET `/reviews/new`
* GET `/reviews/:id/edit`
* POST `/api/:username` (change played status)
* DELETE `/api/:username/:gameshelf` (delete book off shelf)

# `/:username/:gameshelf`
### Shelf Page
This page will show individual game shelf and books included
* GET `/username/:gameshelf`
* POST `/api/:username/:gameshelf`(change played status)
* DELETE `/api/:username/:gameshelf` (delete book off shelf)
