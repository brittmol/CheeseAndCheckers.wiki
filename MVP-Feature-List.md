# MVP Feature List
CheeseAndCheckers, a GoodReads clone, is a website for users to check out new boardgames and review them.

## 1. New account creation, login, logout
* Users can signup, login, and logout
* Users can use a demo login to try the site
* Users can't use certain features without logging in
* Logged in users are re-directed back to last page they were on
* Logged out users are re-directed to last page they were on or `/boardgames`

## 2. Hosting on Heroku

## 3. BoardGames
* Users can view and browse games (GET)

## 4. BoardGame Reviews
* Users can view a specific board game and its reviews (GET)
* Logged in users can post a review of a board game (POST)
* Logged in users can edit and delete their own review (EDIT & DELETE)

## 5. GameShelf
* Logged in users can view saved games in their game shelf lists (GET)
* Logged in users can add new lists to their game shelf (POST)
* Logged in users can add games to their saved lists (EDIT)
* Logged in users can remove games from their saved lists (DELETE)

## 6. Played Status
* Logged in users can change the status of their game (POST, EDIT, & DELETE) => (AJAX)
  * Want to play
  * Currently playing
  * Played
* Logged in users can change this by going to MyBoardGames or to the individual game

## BONUS: Categories
* Users can browse boardgames by category, name, etc (GET)

## BONUS: Search
* Users can search boardgames by key terms (GET)


-----------------------------------

# Pages:
### 0) Splash Page?
### 1) Signup & Login Pages
_user authentication_
* GET `/signup` & `/login`
* POST `/signup` & `/login`
### 2) All BoardGames (Home Page)
* GET `/boardgames`
### 3) BoardGame 
* GET `/boardgames/:boardgame`
### 4) Post a Review 
`/boardgames/:boardgame/reviews/:review`
_need to be logged in_
* GET `reviews/:review`
* POST `reviews/:review`
* EDIT
  * GET `reviews/:review/edit`
  * POST `reviews/:review/edit`
* DELETE
  * GET `reviews/:review/delete`
  * POST `reviews/:review/delete`

### 5) MyBoardGames `/:user` 
_need to be logged in_
* GET `/:user`
* POST `/:user`
* EDIT (AJAX)
* DELETE (AJAX)

