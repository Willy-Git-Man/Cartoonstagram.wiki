## Routes

## Home Page

Read the home feed

* GET /home_page

## Users

Read sign up form

* GET /sign_up

Read log in form

* GET /log_in

Create new user

* POST /new_user

Read user profile page

* GET /users/<int:user_id>

## Posts

Read new post form

* GET /new_post_form

Create a post

* POST /new_post

Delete a post

* DELETE /posts/<int:post_id>

Read a post detail page

* GET /posts/post_id

Update a post

* PUT /posts/post_id


## Comments

Create a new comment

* POST /new_comment

Delete a comment

* DELETE /comments/comment_id

Update a comment

* PUT /comments/comment_id

## Likes

Read/Create a like

* POST /new_like

Delete a like

* DELETE /like_id