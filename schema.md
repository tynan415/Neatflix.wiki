
# `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null,                 |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
 

# `videos`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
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

# `genre_types`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | string    | not null              |

# `genre`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `genre_id`   | integer   | not null, foreign key |
| `video_id`   | integer   | not null, foreign key |
  * `genre_id` - points to genre_types table
  * `video_id` - points to videos table

# `my_list`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, foreign key |
| `video_id`   | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
  * `user_id` - points to users table