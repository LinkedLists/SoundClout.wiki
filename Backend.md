## Backend API routes

### `users`
* `GET /api/user` - returns the user information for the User Search feature
* `GET /api/user/:id` - returns a specific user
* `POST /api/user` - sign up
* `DELETE /api/user` - deletes the user
* `PATCH /api/user` - user edits their profile info

### `tracks`
* `GET /api/user/tracks` - returns tracks the user has uploaded
* `POST /api/user/tracks` - creates a track
* `PATCH /api/user/track/:id` - edit a track
* `DELETE /api//user/track/:id` - delete a track
* `GET /api/user/:id/tracks` - returns tracks a specific user has uploaded

### `likes`
* `GET /api/user/likes` - show the tracks the user has liked
* `POST /api/user/likes` - user likes a track
* `DELETE /api/user/likes/:id` - removes a track the user has liked

### `playlists`
* `GET /api/user/playlists` - shows the playlists the user has created
* `GET /api/user/:id/playlists` - shows the playlists a specific user has created
* `POST /api/user/playlists` - user creates a playlist
* `PATCH /api/user/playlists/:id` - user edits a specific playlist
* `DELETE /api/user/playlists/:id` - user deletes a playlist

### `comments`
not sure yet

### `unsure`
* `POST /api/likes` - like a track
* `DELETE /api/likes` - unlike a track
* `GET /api/playlists` - shows a list of playlists on the homepage
* `GET /api/user/playlists/:id` - shows a specific playlist the user has created
* `GET /api/user/:id/playlists/:id` - shows a specific playlist a specific user has created

