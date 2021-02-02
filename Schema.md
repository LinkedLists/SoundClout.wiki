My schema

# potential tables
* users
* likes
* follows
* songs
* albums
* playlists
* album-playlist joins table
* song-playlist joins table
* user-follow joins table
* user-playlist joins table

# `User`
| column name     | data type | validations               |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user name`       | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |