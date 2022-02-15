
## `users`
| column name | data type | constraints |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar | not null |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |


## `categories` 
| column name | data type | constraints|
| id | integer | not null, primary key |
| name| varchar | not null |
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
| favorites | integer | not null | 
| content | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `categoryId` references `categories` table

//----------------------------------------------//
Table comments {
  id int [pk]
  userId int
  threadId int
  reply int
  content string
  vote int
  created_at datetime [default: `now()`]
  updated_at timestamp
}
Ref: comments.userId > users.id
Ref: comments.reply > comments.id
Ref: comments.threadId > threads.id