# Postgres Database Schema

***

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many reservations`

## `restaurants`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `restaurant_id` | bigint    | not null, primary key |
| `name`          | string    | not null              |
| `address`       | string    | not null              |
| `city`          | string    | not null              |
| `state`         | string    | not null              |
| `zip_code`      | int       | not null              |
| `created_at`    | datetime  | not null              |

* `has many reviews`
* `has many reservations`


## `reviews`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `restaurant_id`   | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[:user_id, :restaurant_id]`
* `belongs_to user`
* `belongs_to restaurant`


## `reservations`

| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `reservation_id` | bigint    | not null, primary key         |
| `user_id`        | bigint    | not null, indexed foreign key |
| `restaurant_id`  | bigint    | not null, indexed foreign key |
| `date`           | date      | not null                      |
| `time`           | time      | not null                      |
| `party_size`     | int       | not null                      |
| `created_at`     | datetime  | not null                      |

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `[:user_id, :restaurant_id]`
* `belongs_to user`
* `belongs_to restaurant`
