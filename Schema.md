My schema

## `Users`
| column name       | data type | validations               |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_name`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

## `Tracks`
| column name   | data type | validations            |
|---------------|-----------|------------------------|
| `id`          | integer   | not null, primary key  |
| `track_title` | string    | not null, indexed      |
| `user_id`     | integer   | not null, foreign key  |

## `Comments`
| column name   | data type | validations                    |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `track_id`    | integer   | not null, indexed, foreign key |
| `comment_id`  | integer   | foreign key                    |

## `Playlists`
| column name      | data type | validations                    |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `playlist_title` | string    | not null                       |
| `user_id`        | integer   | not null, indexed, foreign key |

## `Playlist Joins`
| column name   | data type | validations                    |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `playlist_id` | string    | not null, indexed, foreign key |
| `track_id`    | integer   | not null, indexed, foreign key |

## `Likes`
| column name | data type | validations                    |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `track_id`  | integer   | not null, indexed, foreign key |

