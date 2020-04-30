## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `host_status`     | boolean   | not null                  |
| `age`             | integer   | null ok                   |
| `gender`          | string    | null ok                   |
| `city`            | string    | null ok                   |
| `address`         | string    | null ok                   |
| `languages_list`  | text      | null ok                   |
| `occupation`      | string    | null ok                   |
| `education`       | string    | null ok                   |
| `bio_main`        | text      | null ok                   |
| `bio_whyCS`       | text      | null ok                   |
| `bio_interests_list`| text    | null ok                   |
| `bio_interests_more`| text    | null ok                   |
| `bio_share_host`  | text      | null ok                   |
| `bio_share_guest` | text      | null ok                   |
| `bio_favorites`   | text      | null ok                   |
| `bio_amazing`     | text      | null ok                   |
| `bio_teach`       | text      | null ok                   |
| `countries_visited`| text     | null ok                   |
| `countries_lived` | text      | null ok                   |
| `acceptance_rate` | string    | not null                  |
| `ver_payment`     | boolean   | not null                  |
| `ver_phone`       | boolean   | not null                  |
| `ver_id`          | boolean   | not null                  |
| `ver_address`     | boolean   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `locations`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |       
| `max_guests`      | integer   | not null                  |
| `last_minute`     | boolean   | not null                  |
| `preferred_gender`| string    | null ok                   |
| `kid_friendly`    | boolean   | not null                  |
| `pet_friendly`    | boolean   | not null                  |
| `smoke_ok`        | boolean   | not null                  |
| `has_pets`        | boolean   | not null                  |
| `has_kids`        | boolean   | not null                  |
| `smoke_at_home`   | boolean   | not null                  |
| `wheelchair`      | boolean   | not null                  |
| `sleep_arrangement`| text     | not null                  |
| `address`         | string    | not null                  |
| `longitude`       | string    | not null                  |
| `latitude`        | string    | not null                  |
| `city`            | string    | not null                  |
| `host_id`         | integer   | not null, foreign_key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `host_id`
+ `host_id` references `users`

## `reviews`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `recommend`       | boolean   | not null                  |
| `info`            | text      | not null                  |        
| `reviewer_id`     | integer   | not null, foreign key     |
| `reviewee_id`     | integer   | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `reviewer_id`
+ `reviewer_id` references `users`
+ index on `reviewee_id`
+ `reviewee_id` references `users`