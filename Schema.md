# Postgres Database Schema

## `users`

|  **column name**  | **data type** |        **details**        |
|:------------------|:--------------|:--------------------------|
| `id`              | bigint        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `rh_franchise`    | string        |                           |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many listings`
+ `has_many reviews`
<br></br>

## `properties`

| **column name** | **data type** |           **details**          |
|:----------------|:--------------|:-------------------------------|
| `id`            | bigint        | not null, primary key          |
| `host_id`       | bigint        | not null, indexed, foreign key |
| `property_name` | string        | not null                       |
| `description`   | text          | not null                       |
| `city`          | string        | not null, indexed              |
| `state`         | string        | not null, indexed              |
| `price`         | float         | not null                       |
| `num_beds`      | integer       | not null                       |
| `num_baths`     | float.        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

+ index on `host_id`
+ index on `city`
+ index on `state`
+ `has_many reservations`
+ `belongs_to host`
<br></br>

## `reservations`

|  **column name** | **data type** |           **details**          |
|:-----------------|:--------------|:-------------------------------|
| `id`             | bigint        | not null, primary key          |
| `guest_id`       | bigint        | not null, indexed, foreign key |
| `property_id`    | bigint        | not null, indexed, foreign key |
| `check-in-date`  | datetime      | not null                       |
| `check-out-date` | datetime      | not null                       |
| `num_guests`     | integer       | not null                       |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |

+ index on `guest_id`
+ index on `property_id`
+ `belongs_to user`
+ `belongs_to property`
<br></br>

## `reviews`

|  **column name** | **data type** |           **details**          |
|:-----------------|:--------------|:-------------------------------|
| `id`             | bigint        | not null, primary key          |
| `guest_id`       | bigint        | not null, indexed, foreign key |
| `property_id`    | bigint        | not null, indexed, foreign key |
| `check-in-date`  | datetime      | not null                       |
| `check-out-date` | datetime      | not null                       |
| `num_guests`     | integer       | not null                       |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |

+ index on `guest_id`
+ index on `property_id`
+ `belongs_to user`
+ `belongs_to property`
