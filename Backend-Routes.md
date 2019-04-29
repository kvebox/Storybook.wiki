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
* `GET /api/posts` - returns relevant posts
* `GET /api/posts/:id` - returns a post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - deletes post

### `comments`
* `GET /api/posts/:post_id/comments` - returns relevant comments on a post
* `GET /api/posts/:post_id/comments/:id` - returns a comment on a post
* `POST /api/posts/:post_id/comments` - post a comment on a post
* `PATCH /api/posts/:post_id/comments/:id` - edit a comment on a post
* `DELETE /api/posts/:post_id/comments/:id` - delete a comment on a post
* `GET /api/albums/:album_id/:photo_id/comments` - returns relevant comments on a photo
* `GET /api/albums/:album_id/:photo_id/comments/:id` - returns a comment on a photo
* `POST /api/albums/:album_id/:photo_id/comments` - post a comment on a photo
* `PATCH /api/albums/:album_id/:photo_id/comments/:id` - edit a comment on a photo
* `DELETE /api/albums/:album_id/:photo_id/comments/:id` - delete a comment on a photo

### `likes`
* `POST /api/posts/:post_id/likes` - like a post
* `DELETE /api/posts/:post_id/likes` - unlike a post
* `POST /api/posts/:comment_id/likes` - like a comment
* `DELETE /api/posts/:comment_id/likes` - unlike a comment
* `POST /api/albums/:album_id/photos/:id/likes` - like a photo
* `DELETE /api/albums/:album_id/photos/:id/likes` - unlike a photo

### `albums`
* `GET /api/albums` - returns relevant albums
* `GET /api/albums/:id` - returns an album
* `POST /api/albums` - creates an album
* `DELETE /api/albums/:id` - deletes an album

### `photos`
* `GET /api/albums/:album_id/photos` - returns relevant photos
* `GET /api/albums/:album_id/photos/:id` - returns a photo
* `POST /api/albums/:album_id/photos` - adds a photo
* `DELETE /api/albums/:album_id/photos/:id` - deletes a photo






