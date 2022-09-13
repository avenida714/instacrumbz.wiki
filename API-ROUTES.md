## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/signup



## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/login

## Get all Image posts

Returns all image posted by all users.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/all
  

## Post an Image

Create a new post.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/posts/new-post
  

  

## Delete a post

User can delete owned image/post.

* Require Authentication: True
* Request
  * Method: DELETE
  * URL: /api/posts/:postId
  

## Edit a post

User can delete owned image/post.

* Require Authentication: True
* Request
  * Method: PUT
  * URL: /api/posts/:postId/edit
  

## View Post's comment section

User can view the post's comments

* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/posts/:postId/comments
  * Body: none



## Comment on a post

Logged in user can comment on a post

* Require Authentication: True
* Request
  * Method: POST
  * URL: /api/posts/:postId/comments
  

## Edit a Comment

User can edit owned comment on a post.

* Require Authentication: True
* Request
  * Method: PUT
  * URL: /api/posts/:postId/comments/:commentId
  

## Delete a Comment

Logged in user can delete owned comment on a post.

* Require Authentication: True
* Request
  * Method: DELETE
  * URL: /api/posts/:postId/comments/:commentId
  







