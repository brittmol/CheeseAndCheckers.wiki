## Summary
CheeseAndCheckers is a board game website inspired by goodReads. It is designed for all users to explore a variety of board games and to see reviews to any individual game. Logged-in users can post reviews to an individual game as well as make their own game shelves to save board games to.

## Overall Structure
### List of Features
  * Create an account
  * Login and logout
  * Login as a demo user
  * View board games
  * Search board games
  * View individual board games and it's reviews
  * Add, edit, and delete own reviews
  * Change played status to "Want to Play" or "Played"
  * Add/delete board games to/from game shelves
  * Add, edit, and delete new game shelves

### Back-end
The app was built in express using a sequelize database. The add and edit function on game shelves, the delete functions on reviews, my board games, and game shelves, and the ability to change played status and add books to shelves are AJAX requests that update dynamically on the page. The rest of the posts requests are form request that re-direct to another page.  
### Front-end
The app used Pug to design front-end.
### Libraries used
* bcryptjs for authorization 
* express-session for session authentication
* express-validator
* pugjs for front-end development
* sequelize for database management

## CheeseAndCheckers Pages
### Splash Page

### User Authentication
When the user signs up to the website, their confirmed password is translated into a hashed string using bcrypt and stored in the database. When the user logs in, their password is rehashed and compared to the same stored value in the database to verify credentials. Authorization restrictions are applied to all paths to limit visibility of pages to logged-in users only.


![GitHub Logo](link to image)


### Board Games Page
When the user clicks on the "Board Games" button on the nav bar, they are directed to this page which displays a list of board games and their details. The user is able to click on a game and get redirected to a page that has more information on that individual board game. The User is also able to use the search functionality in the navigation bar and filter the board games to show only those that include the letters/words being searched.

![alt](link to image)

### Individual Board Game Page
### Add and Edit a Review Pages
### My Board Games Page
### About Us Page



When the user clicks on a question in their question feed page, they are re-directed to a Question page with that specific question and all answers relating to that question. Clicking the "Answer" button allows the user to add a new answer to that question.

![alt](link to image)

When the user clicks on the comments icon in an answer post on the Question page, they are re-directed to an Answer page with that specific answer and all comments relating to that question. Clicking the "Comment" button allows the user to add a new comment to that answer.

### New Question
When the user clicks on the navigation bar "Add Question", they are re-directed to a form page that allows the user to ask a question, include content for that question, and choose a category for that question. 

![alt](link to image)

### Edit Question/Answer/Comment
The user will only be able to edit their own posts. When the user clicks on the "edit" button for any of their posts, they are re-directed to a form page that allows the user edit any of their content for their post.

![alt](link to image)

### Delete Question/Answer/Comment
The user will only be able to delete their own posts.  When a user clicks "delete" the question, answer, or comment will be removed from the stream of posts.

![alt](link to image)

