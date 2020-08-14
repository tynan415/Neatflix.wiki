
# `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `my_list_id`      | integer   | not null, foreign key     |
| `password_digest` | string    | not null,                 |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
  * `my_list_id`- points to list belonging to user

# `videos`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `genres`      | array     | not null              |
| `rating`      | integer   |                       |
| `liked`       | boolean   |                       |
| `description` | string    | not null              |
| `created at`  | datetime  | not null              |

# `likes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |
| `video_id`  | integer   | not null, foreign key |
  * `user_id` - points to users table
  * `video_id` - points to videos table

# `genre`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `type`        | string    | not null              |
| `description` | string    | not null              |

# `my_list`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `movie_id`   | integer   | foreign key           |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
  * `user_id` - points to users table