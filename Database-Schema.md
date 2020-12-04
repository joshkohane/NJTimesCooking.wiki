# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|:---------:|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `username`        |   string  | not null, indexed, unique |
| `first_name`      |   string  | not null                  |
| `last_name`       |   string  | not null                  |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `recipes`

| column name   | data type | details                         |
|---------------|:---------:|---------------------------------|
| `id`          |  integer  | not null, primary key           |
| `title`       |   string  | not null, indexed, unique       |
| `yield`       |   string  | not null                        |
| `time`        |   string  | not null                        |
| `description` |    text   | not null                        |
| `author_id`   |  integer  | not null, indexed, foreign_key  |
| `created_at`  |  datetime | not null                        |
| `updated_at`  |  datetime | not null                        |

* index on `title, unique: true`
* index on `author_id`
* `author_id` references `users`

## `ingredients`

| column name   | data type | details                         |
|---------------|:---------:|---------------------------------|
| `id`          |  integer  | not null, primary key           |
| `recipe_id`   |  integer  | not null, indexed, foreign_key  |
| `amount`      |   string  | not null                        |
| `unit`        |   string  |                                 |
| `item`        |   string  | not null                        |
| `created_at`  |  datetime | not null                        |
| `updated_at`  |  datetime | not null                        |

* index on `recipe_id`
* `recipe_id` references `recipes`

## `directions`

| column name   | data type | details                         |
|---------------|:---------:|---------------------------------|
| `id`          |  integer  | not null, primary key           |
| `recipe_id`   |  integer  | not null, indexed, foreign_key  |
| `step_number` |  integer  | not null                        |
| `direction`   |    text   | not null                        |
| `created_at`  |  datetime | not null                        |
| `updated_at`  |  datetime | not null                        |

* index on `recipe_id`
* `recipe_id` references `recipes`

## `saves`

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| `id`        |  integer  | not null, primary key          |
| `recipe_id` |  integer  | not null, indexed, foreign_id  |
| `user_id`   |  integer  | not null, indexed, foreign_id  |
| `created_at`|  datetime | not null                       |
| `updated_at`|  datetime | not null                       |

* joins table
* index on `recipe_id`
* index on `user_id`
* `recipe_id` references `recipes`
* `user_id` references `users`

## Bonus

## `comments`

| column name   | data type | details                        |
|---------------|:---------:|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `comment`     |  string   | not null                       |
| `user_id`     |  integer  | not null, indexed, foreign_id  |
| `recipe_id`   |  integer  | not null, indexed, foreign_id  |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* index on `user_id`
* index on `recipe_id`
* `user_id` references `users`
* `recipe_id` references `recipes`

## `tags`

| column name   | data type | details                         |
|---------------|:---------:|---------------------------------|
| `id`          |  integer  | not null, primary key           |
| `tag`         |   string  | not null                        |
| `recipe_id`   |  integer  | not null, indexed, foreign_key  |
| `created_at`  |  datetime | not null                        |
| `updated_at`  |  datetime | not null                        |

* index on `recipe_id`
* index on `[:tag, :recipe_id], unique: true`
* `recipe_id` references `recipes`