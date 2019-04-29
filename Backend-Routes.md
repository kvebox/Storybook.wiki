# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
### `users`
* `GET /api/users/:id` - displays user profile page
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts/:id` - returns a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - deletes post

### `comments`
* `POST /api/posts/:post_id/comments` - post a comment
* `PATCH /api/posts/:post_id/comments` - edit a comment
* `DELETE /api/posts/:post_id/comments` - delete a comment

### `likes`
* `POST /api/posts/:comment_id/likes` - like a comment
* `DELETE /api/posts/:comment_id/likes` - unlike a comment
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes` - unlike a post





