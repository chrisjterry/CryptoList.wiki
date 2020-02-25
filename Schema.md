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
| `bio`          |   string  | not null                               |
| `primary_role` |   string  | not null                               |
| `location`     |   string  | not null                               |
| `about`        |    text   | not null                               |
| `achievements` |   string  | not null                               |
| `skills`       |   string  | not null                               |
| `created_at`   |  datetime | not null                               |
| `updated_at`   |  datetime | not null                               |

* index on `user_id, unique: true`

## `user_profile_experiences`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `user_profile_id` |  integer  | not null, indexed, foreign key |
| `company_role`    |   string  | not null                       |
| `company_name`    |   string  | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `user_profile_id`

## `user_profile_projects`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `user_profile_id` |  integer  | not null, indexed, foreign key |
| `project_title`   |   string  | not null                       |
| `project_link`    |   string  | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `user_profile_id`

## `user_profile_educations`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `user_profile_id` |  integer  | not null, indexed, foreign key |
| `school_name`     |   string  | not null                       |
| `graduation_year` |  integer  | not null                       |
| `degree_type`     |   string  | not null                       |
| `major`           |   string  | not null                       |
| `gpa`             |  integer  | not null                       |
| `achievements`    |   string  | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `user_profile_id`

