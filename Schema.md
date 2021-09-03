# `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, unique, indexed |
| `username`        | integer   | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true` 
* index on `session_token, unique: true`


# `servers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`       | string    | not null, unique, indexed               |
| `owner_id`    | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `title`
* index on `owner_id`
* `owner_id` references `users`

# `channels`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null, unique, indexed      |
| `server_id`  | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `server_id`
* `server_id` references `servers`


# `messages`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `server_id`  | integer   | not null, foreign key, indexed |
| `author_id`  | integer   | not null, foreign key, indexed |
| `channel_id`  | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `author_id`
* index on `user_id`
* `author_id` references `users`
* `server_id` references `servers`
* `channel_id` references `channels`
# `direct_messages`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |


