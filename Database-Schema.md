# `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | bigint    | not null                  |
| `last_name`       | bigint    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many `listings`
* has_many `trips`
* has_many `reviews`

# `listings`
| column name  | data type |        details        |
|:-------------|:----------|:----------------------|
|`id`          | bigint    | not null, primary key |
|`user_id`     | bigint    | not null, foreign key |
|`place_type`  | string    | not null              |
|`feature`     | string    | not null              |
|`num_of_bath` | integer   | not null              |
|`num_of_bed`  | integer   | not null              |
|`max_guests`  | integer   | not null              |
| `city`       | string    | not null, indexed     |
| `country`    | string    | not null, indexed     |
| `latitude`   | float     | not null              |
| `longitude`  | float     | not null              |
| `price`      | float     | not null              |
| `image`      | string    | not null              |
| `title`      | string    | not null              |
| `description`| text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* belongs_to `user`
* `user_id` references `users`
* index on `user_id` 
* index on `city`
* index on `country`
* has_many `trips`
* has_many `reviews`


# `trips`
| column name   | data type |        details        |
|:--------------|:----------|:----------------------|
| `id`          | bigint    | not null, primary key |
| `traveler_id` | bigint    | not null, foreign key |
| `listing_id`  | bigint    | not null, foreign key |
| `total_price` | float     | not null              |
| `start_date`  | datetime  | not null              |
| `end_date`    | datetime  | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* belongs_to `traveler` 
* belongs_to `listing`
* `traveler_id` references `users`
* `listing_id` references `listings`
* index on `traveler_id`
* index on `listing_id`
* has_many `reviews`


# `reviews`
| column name   | data type |        details        |
|:--------------|:----------|:----------------------|
| `id`          | bigint    | not null, primary key |
| `reviewer_id` | bigint    | not null, foreign key |
| `listing_id`  | bigint    | not null, foreign key |
| `body`        | text      | not null              |
| `rating`      | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* belongs_to `reviewer`
* belongs_to `listing`
* belongs_to `trip`
* `reviewer_id` references `users`
* `listing_id` references `listings`
* index on `reviewer_id`
* index on `listing_id`
