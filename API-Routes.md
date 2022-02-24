Auth/Users
Users can login, signup or log in as a demo user.

* `GET /signup`
* `POST /signup`
* `GET /login`
* `POST /login`

Threads
Authenticated users can view, create, edit, and delete a place.

* `GET /api/threads`
* `GET /api/threads/:threadId`
* `POST /api/threads`
* `PUT /api/threads/:threadId`
* `DELETE /api/thread/:threadId`

Comments
Authenticated users can view, create, edit, and delete comments.

* `GET /api/comments`
* `POST /api/comments`
* `PUT /api/comments/:commentId`
* `DELETE /api/comment/:commentId`