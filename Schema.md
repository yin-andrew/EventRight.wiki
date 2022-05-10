## Users

| column_name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## Events
| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| `id`          | integer    | not null, primary key          |
| `creator_id`  | integer    | not null, foreign key, indexed |
| `event_name`  | string     | not null, unique               |
| `description` | string     | not null                       |
| `location`    | string     | not null                       |
| `category_id` | integer    | not null, foreign key, indexed |
| `start_date`  | date       | not null                       |
| `end_date`    | date       | not null                       |
| `start_time`  | time       | not null                       |
| `end_time`    | time       | not null                       |
| `capacity`    | integer    | not null                       |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

`creator_id` references `users.id`  
`category_id` references `category.id`

## Registration 
| column_name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `registrant_id` | integer   | not null, foreign key, indexed |
| `event_id`      | integer   | not null, foreign key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

`registrant_id` references `users.id`  
`event_id` references `event.id`

## Bookmarks
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign key, indexed |
| `event_id`    | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

`user_id` references `user.id`  
`event_id` references `event.id`

## Categories
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `category`  | string    | not null              |
