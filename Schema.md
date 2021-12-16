# What I'm Schema-ing

## `users`
| column name       | data type | details                   |
|:----------------- |:----------|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `username, unique: true`
- index on `email, unique: true'
- index on `session_token, unique: true`
- `has_many reservations`
- `has_many reviews`


## `spots`
| column name            | data type | details               |
|:-----------------------|:----------|:----------------------|
| `id`                   | integer   | not null, primary key |
| `title`                | string    | not null              |
| `description`          | string    | not null              |
| `location`             | integer   | not null, indexed     |
| `amenities`            | string    | not null              |
| `campsite_description` | string    | not null              |
| `guests_allowed`       | integer   | not null              |
| `activities`           | string    | not null              |
| `terrain`              | string    | not null              |

## hi Tahj
Considering splitting tables out for campsite area, activities, terrain, and spot checkout policy details. These are boxes that live under the [individual spots' deep links](https://www.hipcamp.com/en-US/colorado/white-river-1/elk-wallow-campground). It might be easier to maintain a boolean of what's available vs what isn't. Please let me know your thoughts.

- index on `location`
- `has_many reservations`
- `has_many reviews`

## `reservations`
| column name         | data type | details               |
|:--------------------|:----------|:----------------------|
| `id`                | integer   | not null, primary key |
| `user_id`           | integer   | not null              |
| `spot_id`           | integer   | not null              |
| `reservation_start` | datetime  | not null              |
| `reservation_end`   | datetime  | not null              |
- `user_id` references `users`
- `spot_id` references `spots`
- `has many users`
- `belongs to spots`

## `reviews`
| column name         | data type | details               |
|:--------------------|:----------|:----------------------|
| `id`                | integer   | not null, primary key |
| `user_id`           | integer   | not null              |
| `spot_id`           | integer   | not null              |
| `body`              | string    | not null              |
| `rating`            | string    | not null              |
- `user_id` references `users`
- `spot_id` references `spots`
- `belongs to users`
- `belongs to spots`
