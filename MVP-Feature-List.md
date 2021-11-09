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
* Users can browse games
* Users can click on any game to see details of that game

## 4. Reviews
* Logged in users can post a review of a boardgame

## 5. MyBoardGames
* Logged in users can display all saved games

## 6. BoardGamesShelf
* Logged in users can add games to their saved lists
* Logged in users can also add new lists

## 7. Played Status
* Logged in users can change the status of their game
  * Want to play
  * Currently playing
  * Played
* Logged in users can change this by going to MyBoardGames or to the individual game

## 8. BONUS: Categories
* Users can browse boardgames by category, name, etc

## 9. BONUS: Search
* Users can search boardgames by key terms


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

