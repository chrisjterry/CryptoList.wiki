# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `name`            |   string  | not null                  |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`

## `profiles`

| column name  | data type | details                                |
|--------------|:---------:|----------------------------------------|
| `id`           |  integer  | not null, primary key                  |
| `user_id`      |  integer  | not null, indexed, unique, foreign key |
| `bio`          |   string  |                                        |
| `role`         |   string  |                                        |
| `location`     |   string  |                                        |
| `about`        |    text   |                                        |
| `achievements` |    text   |                                      |
| `skills`       |    text   |                                      |
| `created_at`   |  datetime | not null                               |
| `updated_at`   |  datetime | not null                               |

* index on `user_id, unique: true`
* `user_id` references `users`

## `profile_experiences`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `profile_id` |  integer  | not null, indexed, foreign key |
| `company_role`    |   string  | not null                       |
| `company_name`    |   string  | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `profile_id`
* `profile_id` references `profiles`

## `profile_projects`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `profile_id` |  integer  | not null, indexed, foreign key |
| `project_title`   |   string  | not null                       |
| `project_link`    |   string  | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `profile_id`
* `profile_id` references `profiles`

## `profile_educations`

| column name     | data type | details                        |
|-----------------|:---------:|--------------------------------|
| `id`              |  integer  | not null, primary key          |
| `profile_id` |  integer  | not null, indexed, foreign key |
| `school_name`     |   string  | not null                       |
| `graduation_year` |  integer  | not null                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

* index on `profile_id`
* `profile_id` references `profiles`

## `companies`

| column name   | data type | details                        |
|---------------|:---------:|--------------------------------|
| `id`            |  integer  | not null, primary key          |
| `owner_id`       |  integer  | not null, indexed, unique foreign key |
| `company_name`  |   string  | not null                       |
| `website`       |   string  |                                |
| `location`       |   string  |                                |
| `headcount`       |   integer |                                |
| `tagline`       |   string  |                                |
| `overview`      |    text   |                                |
| `culture`       |    text   |                                |
| `amount_raised` |  integer  |                                |
| `total_rounds`  |  integer  |                                |
| `valuation`  |  integer  |                                |
| `created_at`    |  datetime | not null                       |
| `updated_at`    |  datetime | not null                       |

* index on `owner_id, unique: true`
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
* `company_id` references `companies`

## `company_perks`

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `company_id`  |  integer  | not null, indexed, foreign key |
| `perk_description`  |  string  | not null                 |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* index on `company_id`
* `company_id` references `companies`

## `company_investors`

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `company_id`  |  integer  | not null, indexed, foreign key |
| `investor_name`  |  string  | not null                 |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* index on `company_id`
* `company_id` references `companies`

## `jobs`

| column name      | data type | details                        |
|------------------|:---------:|--------------------------------|
| `id`               |  integer  | not null, primary key          |
| `owner_id`         |  integer  | not null, indexed, foreign key |
| `company_id`       |  integer  | not null, indexed, foreign key |
| `job_title`      |    string   | not null                       |
| `description`      |    text   | not null                       |
| `location`         |   string  | not null                       |
| `job_type`         |   string  | not null                       |
| `salary`           |  integer  | not null                       |
| `currency`    |   string  | not null                       |
| `years_experience` |  integer  | not null                       |
| `created_at`       |  datetime | not null                       |
| `updated_at`       |  datetime | not null                       |

* index on `owner_id`
* `owner_id` references `users`
* index on `company_id`
* `company_id` references `companies`

## `applications`

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| `id`           |  integer  | not null, primary key          |
| `applicant_id` |  integer  | not null, indexed, foreign key |
| `job_id`       |  integer  | not null, indexed, foreign key |
| `note`         |    text   | not null                       |
| `resume_link`  |   string  | not null                       |
| `created_at`   |  datetime | not null                       |
| `updated_at`   |  datetime | not null                       |

* index on `applicant_id`
* `applicant_id` references `users`
* index on `job_id`
* `job_id` references `jobs`