`users`
| column name     | data type  | details               |
|-----------------|------------|-----------------------|
| `id`              | integer    | not null, primary key |
| `email`           | string     | not null, unique      |
| `username`        | string     | not null, unique      |
| `password_digest` | string     | not null              |
| `date_of_birth`   | date       | not null              |
| `created_at`      | datetime   | not null              |
| `updated_at`      | datetime   | not null              |
* index on email, unique: true 
* index on username, unique: true 
