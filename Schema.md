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
| `rh_franchise`    | string        | indexed                   |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ index on `rh_franchise`
+ `has_many reservations`
+ `has_many properties`
+ `has_many reviews`
<br></br>

## `properties`

| **column name** | **data type** |           **details**          |
|:----------------|:--------------|:-------------------------------|
| `id`            | integer       | not null, primary key          |
| `host_id`       | integer       | not null, indexed, foreign key |
| `host_name`     | integer       | not null                       |
| `property_name` | string        | not null                       |
| `description`   | text          | not null                       |
| `city`          | string        | not null, indexed              |
| `state`         | string        | not null, indexed              |
| `price`         | float         | not null                       |
| `num_beds`      | integer       | not null                       |
| `num_baths`     | integer       | not null                       |
| `lat`           | integer       | not null                       |
| `lng`           | integer       | not null                       |
| `rh_franchise`  | string        | not null                       |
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
| `id`             | integer        | not null, primary key          |
| `guest_id`       | integer       | not null, indexed, foreign key |
| `property_id`    | integer       | not null, indexed, foreign key |
| `check_in_date`  | date          | not null                       |
| `check_out_date` | date          | not null                       |
| `num_guests`     | integer       | not null                       |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |

+ index on `guest_id`
+ index on `property_id`
+ `belongs_to guest`
+ `belongs_to property`
<br></br>

## `reviews`

|  **column name** | **data type** |           **details**          |
|:-----------------|:--------------|:-------------------------------|
| `id`             | integer       | not null, primary key          |
| `guest_id`       | integer       | not null, indexed, foreign key |
| `property_id`    | integer       | not null, indexed, foreign key |
| `rating`         | integer       | not null                       |
| `review`         | text          | not null                       |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |
| `reviewer_name`  | string        |                                |
| `review_date`    | string        |                                |

+ index on `guest_id`
+ index on `property_id`
+ `belongs_to guest`
+ `belongs_to property`
