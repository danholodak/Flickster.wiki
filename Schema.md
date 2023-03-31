
# Postgres Database Schema

# `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `age`             | integer       | not null                  |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `display_name`    | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email, unique: true`
* index on `display_name, unique: true`
* index on `session_token, unique: true`
* `has_many :photos` 
* `has_many :comments`
* `has_many :photo_comments, through: :photos`
* `has_many :photos_commented, through: :comments`

# `photos`
| **column name**   | **data type** | **details**                   |
|-------------------|---------------|-------------------------------|
| `id`              | bigint        | not null, primary key         |
| `title`           | string        | not null, indexed             |
| `user_id`         | bigint        | not null, foreign key, indexed|
| `created_at`      | datetime      | not null                      |
| `updated_at`      | datetime      | not null                      |

* index on `title`
* `user_id` references `users`
* `has_many :comments`
* `belongs_to :user`
* `has_many :commenters, through: :comments`

# `comments`
| **column name**   | **data type** | **details**                   |
|-------------------|---------------|-------------------------------|
| `id`              | bigint        | not null, primary key         |
| `content`         | text          | not null                      |
| `commenter_id`    | bigint        | foreign key, indexed, not null|
| `photo_id`        | bigint        | foreign key, indexed, not null|
| `created_at`      | datetime      | not null                      |
| `updated_at`      | datetime      | not null                      |

* `belongs_to :photo`
* `belongs_to :commenter`
* `commenter_id` references `users`
* `photo_id` references `photos`
