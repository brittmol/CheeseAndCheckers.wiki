
## Users Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null|

* (hashedPassword string.binary)

## BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| title | string | not null, unique |
| summary| text | not null |
| company| string | not null |
| categoryId | integer | not null, foreign key |

* `categoryId` references the `Categories` table

## Reviews Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| comment| text| not null |
| boardGameId| integer | not null, foreign key|
| userId | integer | not null, foreign key|

* `boardGameId` references the `BoardGames` Table
* `userId` references the `Users` table

## GameShelves Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| shelfName | string| not null |

## Categories Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| category | string | not null |

## JOIN_GameShelves_BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| gameShelfId | integer | not null, foreign key |
| boardGameId | integer | not null, foreign key |

* `gameShelfId` references the `GameShelves` Table
* `boardGameId` references the `BoardGames` Table


## JOIN_Categories_BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| categoryId | integer | not null, foreign key |
| boardGameId | integer | not null, foreign key |

* `categoryId` references the `Categories` Table
* `boardGameId` references the `BoardGames` Table

