## Routes

## Home Page

GET the home feed

* GET /home_page

## Users

GET sign up form

* GET /sign_up

GET log in form

* GET /log_in

Create new user

* POST /new_user

GET user profile page

* GET /users/<int:user_id>

## Posts

GET new post form

* GET /new_post_form

Make a new post

* POST /new_post

DELETE a post

* DELETE /posts/<int:post_id>

Visit a post detail page

* GET /posts/post_id

Update a post

* PUT /posts/post_id


## Comments

CREATE a new comment

* POST /new_comment

DELETE a comment

* DELETE /comments/comment_id

UPDATE a comment

* PUT /comments/comment_id

## Likes

CREATE a like

* POST /new_like

DELETE a like

* DELETE /like_id