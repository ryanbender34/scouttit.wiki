[DB Diagram](https://dbdiagram.io/d/620bc835485e433543b74c0c)


## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, unique |
| handle | varchar | not null, unique |
| hashedPassword | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |


## `categories` 
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar | not null |
| description | text | not null |
| image | varchar | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `threads`
| column name | data type | constraints|
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null |
| title | varchar | not null |
| description | text | |
| categoryId | integer | not null |
| views | integer | not null |
| likes | integer | not null | 
| content | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `categoryId` references `categories` table

## `comments`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| authorId | integer | not null |
| threadId | integer | not null |
| reply | integer | |
| content | text | not null |
| vote | int | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `authorId` references `users` table
* `threadId` references `threads` table
