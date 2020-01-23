# Back End Routes

## HTML
  * `GET/ StaticPagesControl#root`

## API Endpoints
## users
  * `GET/api/users`  - displays user information
  * `POST/api/users` - for sign up

## session
  * `POST/api/session`  - log in
  * `DELETE/api/session` - log out

## posts
  * `GET/api/posts`  - returns relevant posts
  * `GET/api/posts/:id`  - returns a post
  * `PATCH/api/posts`  - edits a post
  * `POST/api/posts`  - creates a post
  * `DELETE/api/posts` - deletes a post

## likes
  * `POST/api/posts/:post_id/likes`  - likes a post
  * `DELETE/api/posts/:post_id/likes` - unlikes a post

## comments
  * `POST/api/posts/:post_id/comments`  - comments on a post
  * `DELETE/api/posts/:post_id/comments` - deletes a comment
