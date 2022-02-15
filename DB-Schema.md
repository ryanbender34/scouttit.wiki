Table users {
  id int [pk, increment] // auto-increment
  username varchar
  email varchar
  hashedpassword varchar
  created_at timestamp
  updated_at timestamp
}

Table categories {
  id int [pk]
  name varchar
  description text
  image string
  created_at datetime [default: `now()`]
  updated_at timestamp
 }
//----------------------------------------------//
Table threads {
  id int [pk]
  authorId int
  name string [not null]
  age int [not null]
  category_id int [not null]
  views int
  status string [not null]
  created_at datetime [default: `now()`]
  updated_at timestamp 
}
Ref: threads.authorId > users.id
Ref: threads.category_id > categories.id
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