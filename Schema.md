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
| `first_name`   |   string  | not null                               |
| `last_name`    |   string  | not null                               |
| `bio`          |   string  | not null                               |
| `primary_role` |   string  | not null                               |
| `location`     |   string  | not null                               |
| `about`        |    text   | not null                               |
| `achievements` |   string  | not null                               |
| `skills`       |   string  | not null                               |
| `created_at`   |  datetime | not null                               |
| `updated_at`   |  datetime | not null                               |

* index on `user_id, unique: true`
* `user_id` references `users`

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
* `user_profile_id` references `user_profiles`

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
* `user_profile_id` references `user_profiles`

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
* `user_profile_id` references `user_profiles`

## `company_profiles`

| column name   | data type | details                        |
|---------------|:---------:|--------------------------------|
| `id`            |  integer  | not null, primary key          |
| `owner_id`       |  integer  | not null, indexed, foreign key |
| `company_name`  |   string  | not null                       |
| `tagline`       |   string  | not null                       |
| `overview`      |    text   | not null                       |
| `culture`       |    text   | not null                       |
| `amount_raised` |  integer  | not null                       |
| `total_rounds`  |  integer  | not null                       |
| `investors`     |   string  | not null                       |
| `created_at`    |  datetime | not null                       |
| `updated_at`    |  datetime | not null                       |

* index on `owner_id`
* `owner_id` references `users`

## `company_employees`

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `employee_id`     |  integer  | not null, indexed, foreign key |
| `company_id`  |  integer  | not null, indexed, foreign key |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* index on `employee_id`
* `employee_id` references `users`
* index on `company_id`
* `company_id` references `company_profiles`

## `jobs`

| column name      | data type | details                        |
|------------------|:---------:|--------------------------------|
| `id`               |  integer  | not null, primary key          |
| `owner_id`         |  integer  | not null, indexed, foreign key |
| `company_id`       |  integer  | not null, indexed, foreign key |
| `description`      |    text   | not null                       |
| `location`         |   string  | not null                       |
| `job_type`         |   string  | not null                       |
| `salary`           |  integer  | not null                       |
| `currency_type`    |   string  | not null                       |
| `years_experience` |  integer  | not null                       |
| `created_at`       |  datetime | not null                       |
| `updated_at`       |  datetime | not null                       |

* index on `owner_id`
* `owner_id` references `users`
* index on `company_id`
* `company_id` references `company_profiles`

## `applications`

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`           |  integer  | not null, primary key          |
| `applicant_id` |  integer  | not null, indexed, foreign key |
| `company_id`   |  integer  | not null, indexed, foreign key |
| `note`         |    text   | not null                       |
| `resume_link`  |   string  | not null                       |
| `created_at`   |  datetime | not null                       |
| `updated_at`   |  datetime | not null                       |

* index on `applicant_id`
* `applicant_id` references `users`
* index on `company_id`
* `company_id` references `company_profiles`

## `icos`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `owner_id`        |  integer  | not null, indexed, foreign key |
| `company_id`      |  integer  | not null, indexed, foreign key |
| `token_name`      |   string  | not null                       |
| `description`     |   string  | not null                       |
| `ico_link`        |   string  | not null                       |
| `whitepaper_link` |   string  | not null                       |
| `coins_offered`   |  integer  | not null                       |
| `total_coins`     |  integer  | not null                       |
| `start_date`      |    date   | not null                       |
| `end_date`        |    date   | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `owner_id`
* `owner_id` references `users`
* index on `company_id`
* `company_id` references `company_profiles`
