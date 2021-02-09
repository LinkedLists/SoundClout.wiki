My schema

## `users`
| column name       | data type | validations               |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_name`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

## `tracks`
| column name   | data type | validations            |
|---------------|-----------|------------------------|
| `id`          | integer   | not null, primary key  |
| `track_title` | string    | not null, indexed      |
| `user_id`     | integer   | not null, foreign key  |

* `user_id` is a foreign key to `users`

## `comments`
| column name   | data type | validations                    |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `track_id`    | integer   | not null, indexed, foreign key |
| `comment_id`  | integer   | foreign key                    |

* `comment_id` is a foreign key to `comments`

## `playlists`
| column name      | data type | validations                    |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `playlist_title` | string    | not null                       |
| `user_id`        | integer   | not null, indexed, foreign key |

* `user_id` is a foreign key to `users`

## `playlist_joins`
| column name   | data type | validations                    |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `playlist_id` | string    | not null, indexed, foreign key |
| `track_id`    | integer   | not null, indexed, foreign key |

* `playlist_id` is a foreign key to `playlists`
* `track_id` is a foreign key to `tracks`

## `likes`
| column name | data type | validations                    |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `track_id`  | integer   | not null, indexed, foreign key |

* `user_id` is a foreign key to `users`
* `track_id` is a foreign key to `tracks`

