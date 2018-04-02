`User`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `last_name`       | string    | not null                  |
| `first_name`      | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

`List`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, indexed, foreign_key     |
| `name`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `user_id` references `user`

`Task`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `list_id`         | integer   | not null, indexed, foreign_key    |
| `description`     | string    | not null                  |
| `due_date`        | date      |                           |
| `estimate`        | integer   |                           |
| `completed`       | boolean   | not null                  |

+ `list_id` references `list`
+ `estimate` will store minutes 
