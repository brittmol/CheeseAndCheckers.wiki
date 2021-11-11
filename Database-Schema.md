
## Users Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null|
hashedPassword string.binary

## BoardGames Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| title | string | not null |
| summary| text| |
| company| string| |
| userId | integer | not null, foreign key |
| categoryId | integer | not null, foreign key |

`userId` references the `Users` table,
`categoryId` references the `Categories` table

## Reviews Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| comment| text| not null |
| boardGameId| integer | not null, foreign key|
| userId | integer | not null, foreign key|

`boardGameId` references the `BoardGames` Table,
`userId` references the `Users` table

## GameShelf Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| listName| string| not null |

## Categories Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| category | string | not null |


