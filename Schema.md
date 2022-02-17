#users table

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