My schema

# `User`
| column name     | data type | validations               |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user name`       | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |