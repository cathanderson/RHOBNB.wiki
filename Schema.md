## `Users`

|  **column name**  | **data type** |        **details**        |
|:-----------------:|:-------------:|:-------------------------:|
| `id`              | bigint        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many `reservations`
+ has_many `listings`
+ has_many `reviews`