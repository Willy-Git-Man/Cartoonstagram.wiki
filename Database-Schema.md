## Users

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(50)  | not null, unique |
| email | string | not null, unique |
| hashPassword| string | not null|
| profile_img_src | text | nullable |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Posts

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| img_src | text | not null |
| caption_content | text | nullable |
| location | string | nullable |
| userId | integer | not null, foreign key references Users |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Comments

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| comment_content | text | not null |
| userId | integer | not null, foreign key references Users |
| postId | integer | not null, foreign key references Posts |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## Likes

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| userId | integer | not null, foreign key references Users |
| postId | integer | not null, foreign key references Posts |


## Followers

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| followedId | integer | not null, foreign key references Users |
| followerId | integer | not null, foreign key references Users |