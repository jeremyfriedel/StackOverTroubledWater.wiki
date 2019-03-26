# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `score`           | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `category_id`        | integer   | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ `category_id` references `category`
+ index on `author_id`

## `answers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `question_id`        | datetime  | not null, indexed, foreign key |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |



+ `author_id` references `users`
+ `question_id` references `questions`

+ index on `author_id`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `type`            | boolean   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `answer_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

*  `type` indicates like or dislike

+ `user_id` references `users`  
+ `answer_id` references `answers`
+ index on `[:answer_id, :user_id], unique: true`
+ index on `:user_id, unique: true`

## `categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null,                      |
| `description`     | string    | not null,                      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
