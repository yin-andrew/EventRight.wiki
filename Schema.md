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
| `start_date`  | date       | not null                       |
| `end_date`    | date       | not null                       |
| `start_time`  | time       | not null                       |
| `end_time`    | time       | not null                       |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

`creator_id` references `users.id`


