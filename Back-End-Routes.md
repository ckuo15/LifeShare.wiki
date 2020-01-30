# Back End Routes

## HTML
  * `GET/ StaticPagesControl#root`

## API Endpoints
## users
  * `GET/api/users`  - displays user information. can take in parameters to be filtered by current user
  * `POST/api/users` - for sign up
  * `GET /api/users/:id` - gets the information needed to display profile component 
  
## session
  * `POST/api/session`  - log in
  * `DELETE/api/session` - log out

## posts
  * `GET/api/posts`  - returns relevant posts posts can be filtered by current user to return a feed, search terms, etc.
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
