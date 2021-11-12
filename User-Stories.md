# User Stories

## BoardGames 
* As a user, I want to be able to view all games, so I can find new ones to play. (GET)
## Game shelf
* As a logged in user, I want to be able to save/add/remove games to and from  my game shelf, So I can see the games that I'm interested in. (POST, EDIT, DELETE)
* As a logged in user, I want to be able to add game shelves so I can organize the games I save. (POST, DELETE)
## Reviews
* As a user, I want to be able to view all reviews for a game, so I can consider if it is a game worth playing. (GET)
* As a logged in user, I want to write a review of a game, so I can share my experience with others. (POST)
* As a logged in user, I want to be able to edit and delete any of my reviews, so I don’t embarrass myself. (EDIT, DELETE)
## Played status
* As a logged in user, I want to change my status to “want to play”, which will add that game to my “want to play” list, so I can play that game when I am ready. (EDIT)
* As a logged in user, I want to change my status to “have played”, which will add that game to my “have played” list, so I can play that game again. (EDIT)
* As a logged in user, I want to be able to change my status back to nothing. (EDIT/DELET)

-----------------------------------------------------------------

## Sign Up 
* As a User, I want to create an account so I can use the website.
### Acceptance Criteria
* Sign Up form can be accessed via `/signup`
* User will need to fill out form fields: username, valid email, create new password, and confirm password
* After filling out form and clicking a Submit button, User account is created
* User is redirected to `/boardgames` (HOME) page
* User's name is displayed at top of page to indicated User is logged in

## Login 
* As a User, I want to login to my account so I can use the website.
### Acceptance Criteria
* Login form included on `/user/login`
* User will need to fill out form fields: valid email and password
* After filling out form and clicking a Submit button, User account is logged into
* User is redirected to `/boardgames` (HOME) page
* User's name is displayed at top of page to indicated User is logged in

## Logout
* As a User, I want to log out of my account when I am done using the website.
### Acceptance Criteria
* A link/button on header can be clicked to Logout of User's account
* User is redirected to home page `/boardgames` with option to log in at top of page

## Demo User
* As a User, I want to bypass the sign up process and be able to use the website's full functionality.
### Acceptance Criteria
* A link/button on header can be clicked to Login as a Demo User
* User is redirected to `/boardgames` page
* The name "Demo User" is displayed at top of page to indicated Demo User is logged in


