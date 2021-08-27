# `users`
| column name     | data type  | details               |
|-----------------|------------|-----------------------|
| `id`              | integer    | not null, primary key |
| `email`           | string     | not null, unique      |
| `username`        | string     | not null, unique      |
| `password_digest` | string     | not null              |
| `date_of_birth`   | date       | not null              |
| `created_at`      | datetime   | not null              |
| `updated_at`      | datetime   | not null              |
* index on `email, unique: true` 
* index on `username, unique: true`
* index on `session_token, unique: true`
* user `has_many` servers 
* user `has_many` channels `through` servers 
* user `has_many` messages, `dependent: destroy`

# `servers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, unique               |
| `owner_id`    | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* title `unique: true`
* server `belongs_to` user
* server `has_many` channels

# `channels`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null, unique               |
| `owner_id`   | integer   | not null, foreign key, indexed |
| `server_id`  | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `owner_id`
* index on `server_id`
* channel `belongs_to` server
* channel `belongs_to` user 
* channel `has_many` messages

# `messages`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null, unique               |
| `author_id`  | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `author_id`
* message `belongs_to` user

