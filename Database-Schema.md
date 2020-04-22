## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `hosting_ids`     | integer   | not null,                 |
| `booking_ids`     | integer   | not null,                 |
| `info`            | text      | not null,                 |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `hosting_ids` references `bookings`
+ `booking_ids` references `bookings`

## `locations`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `type`            | boolean   | not null                  |
| `photos`          | text      | not null                  |         
| `calendar`        | text      | not null                  |
| `info`            | text      | not null                  |
| `host_id`         | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `host_id`
+ `host_id` references `users`

## `reviews`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `info`            | text      | not null                  |        
| `reviewer_id`     | integer   | not null                  |
| `reviewee_id`     | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `reviewer_id`
+ `reviewer_id` references `users`
+ index on `reviewee_id`
+ `reviewee_id` references `users`

## `bookings`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `info`            | text      | not null                  |        
| `location_id`     | integer   | not null                  |
| `host_id`         | integer   | not null                  |
| `guest_id`        | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `location_id`
+ `location_id` references `locations`
+ index on `host_id`
+ `host_id` references `users`
+ index on `guest_id`
+ `guest_id` references `users`