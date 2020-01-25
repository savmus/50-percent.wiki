With use of ActiveStorage for images.

### users
| Name             | Data Type | Details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| avatar_id        | integer   | foreign key, indexed      |
| username         | string    | not null, unique, indexed |
| email            | string    | not null, unique, indexed |
| session_token    | string    | not null, unique, indexed |
| password_digest  | string    | not null                  |
| gender           | string    | not null                  |
| first_name       | string    |                           |
| last_name        | string    |                           |
| birthday         | date      |                           |
| bio              | text      |                           |
| city             | string    |                           |
| state            | string    |                           |
| country          | string    |                           |
| website          | string    |                           |
| twitter          | string    |                           |
| facebook         | string    |                           |
| instagram        | string    |                           |
| created_at       | datetime  |                           |
| updated_at       | datetime  |                           |
* index on avatar_id
* avatar_id references photos
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### photos
| Name              | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| user_id           | integer   | not null, foreign key, indexed |
| title             | string    |                                |
| description       | text      |                                |
| location          | string    |                                |
| date              | date      |                                |
| created_at        | datetime  |                                |
| updated_at        | datetime  |                                |
* index on user_id
* user_id references users

### comments
| Name              | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| author_id         | integer   | not null, foreign key, indexed |
| photo_id          | integer   | not null, foreign key, indexed |
| content           | text      | not null                       |
| created_at        | datetime  |                                |
| updated_at        | datetime  |                                |
* index on author_id
* author_id references users
* index on photo_id
* photo_id references photos

### follows
| Name        | Data Type | Details                        |
|------------ |-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, foreign key, indexed |
| followee_id | integer   | not null, foreign key, indexed |
| created_at  | datetime  |                                |
| updated_at  | datetime  |                                |
* index on follower_id
* follower_id references users
* index on followee_id
* followee_id references users

### likes
| Name       | Data Type | Details                        |
|------------|-----------|--------------------------------|
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, foreign key, indexed |
| photo_id   | integer   | not null, foreign key, indexed |
| created_at | datetime  |                                |
| updated_at | datetime  |                                |
* index on user_id
* user_id references users
* index on photo_id
* photo_id references photos