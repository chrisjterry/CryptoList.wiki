# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `user_profiles`

| column name  | data type | details                                |
|--------------|:---------:|----------------------------------------|
| `id`           |  integer  | not null, primary key                  |
| `user_id`      |  integer  | not null, indexed, unique, foreign key |
| `bio`          |   string  |                                        |
| `primary_role` |   string  |                                        |
| `location`     |   string  |                                        |
| `about`        |    text   |                                        |
| `achievements` |   string  |                                        |
| `skills`       |   string  |                                        |
| `created_at`   |  datetime | not null                               |
| `updated_at`   |  datetime | not null                               |

* index on `user_id, unique: true`
