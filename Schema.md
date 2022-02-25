# `users`

| column_name       | data-type | details                      |
|-------------------|-----------|------------------------------|
| `id`              | integer   | null false, primary key      |
| `name`            | string    | null false, indexed          |
| `email`           | string    | null false, unique           |
| `password_digest` | string    | null false                   |
| `session_token`   | string    | null false, indexed, unique  |
| `gender`          | string    |                              |
| `birthday`        | string    |                              |
| `location`        | string    |                              |
| `weight`          | integer   |                              |
| `time_created`    | datetime  | null false                   |
| `time_updated`    | datetime  | null false                   |

- index on users `name`
- email `unique: true`
- index on users `session_token, unique: true`

# `routes`

| column name     | data-type | details                 |
|-----------------|-----------|-------------------------|
| `id`            | integer   | null false              |
| `activity_type` | string    | null false              |
| `distance`      | float     | null false              |
| `title`         | string    | null false              |
| `path`          | array     | null false              |
| `user_id`       | integer   | null false, foreign key |
| `time_created`  | datetime  | null false              |
| `time_updated`  | datetime  | null false              |

- index on users `user_id`
- // `path` is going to hold nested arrays of positions that are made of `latitude` and `longitude`

# `activities`

| column name     | data-type | details             |
|-----------------|-----------|---------------------|
| `activity_type` | string    | null false          |
| `date`          | date      | null false          |
| `hours`         | integer   | null false          |
| `minutes`       | integer   | null false          |
| `seconds`       | integer   | null false          |
| `distance`      | float     | null false          |
| `description`   | text      |                     |
| `time`          | time      | null false          |
| `time_created`  | datetime  | null false          |
| `time_updated`  | datetime  | null false          |
| `title`         | string    | null false          |
| `user_id`       | integer   | null false, indexed |

- index on users `user_id`
