
## Users Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null|

(hashedPassword string.binary)

## BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| title | string | not null |
| summary| text | not null |
| company| string | not null |
| category_id | integer | not null, foreign key |

`category_id` references the `Categories` table

## Reviews Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| comment| text| not null |
| boardGame_id| integer | not null, foreign key|
| user_id | integer | not null, foreign key|

`boardGame_id` references the `BoardGames` Table,
`user_id` references the `Users` table

## GameShelf Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| list_name| string| not null |

## Categories Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| category | string | not null |

## JOIN_Users_BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| user_id | integer | not null |
| boardGame_id | integer | not null |

## JOIN_GameShelf_BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| game_shelf_id | integer | not null |
| boardGame_id | integer | not null |

## JOIN_Categories_BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| category_id | integer | not null |
| boardGame_id | integer | not null |
