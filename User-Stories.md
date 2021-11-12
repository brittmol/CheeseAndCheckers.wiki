# User Stories

## Board Games 
* As a user, I want to be able to view all games, so I can find new ones to play. (GET)

## Game Shelf
* As a logged in user, I want to be able to save/add/remove games to and from  my game shelf, So I can see the games that I'm interested in. (POST, EDIT, DELETE)
* As a logged in user, I want to be able to add game shelves so I can organize the games I save. (POST, DELETE)

## Reviews
### View Reviews
* As a user, I want to be able to view all reviews for a game, so I can consider if it is a game worth playing. (GET)
### Acceptance Criteria
* The page for a specific game, there is a community reviews section at the bottom
* In the community reviews section, all of the reviews for a particular board game are displayed
* Each review contains the username of the author and their comment
### Create Reviews
* As a logged in user, I want to write a review of a game, so I can share my experience with others. (POST)
### Acceptance Criteria
On the page for a specific board game:
* There is a section the top of the reviews letting the user know they can leave a review
* There should be either an indicator that the user is logged in (via text or profile photo) and able to leave a review or a prompt to log in to leave a review
* There is a button that will direct the user to the form to leave a review (or prompt a login)
On the review form page: 
* The name of the game for which a user is leaving the review is displayed, including a link back to the page with the specific board game
* There is a label and a textarea for user input with a default value in the textarea to prompt the user to leave their review
* There is a submit button which navigates back to the place where the review will live (the page for the specific board game)
On the page for the user's saved games: 
* There is a list of board games the user has reviewed, including the content of the reviews
### Edit and Delete Reviews
* As a logged in user, I want to be able to edit and delete any of my reviews should I change my mind or want to fix a typo. (EDIT, DELETE)
### Acceptance Criteria
* A user can edit or delete any of their reviews from the saved games page
* A user can edit or delete a review for a specific game from the game's page in the community reviews section

## Played Status
* As a logged in user, I want to change my status to “want to play”, which will add that game to my “want to play” list, so I can play that game when I am ready. (EDIT)
* As a logged in user, I want to change my status to “have played”, which will add that game to my “have played” list, so I can play that game again. (EDIT)
* As a logged in user, I want to be able to change my status back to nothing. (EDIT/DELETE)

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


