# API Endpoints

### `users`
- `GET /api/users/:id` - returns the users profile information
- `POST /api/users/` - user sign up
<!-- I would use `DELETE` if I wanted a user to delete their account and associated information -->

### `songs`
- `GET /api/users/:id/albums/:id/songs` - returns all songs from an album owned by a user
- `POST /api/users/:id/albums/:id/songs` - adds a song to an album owned by the user
- `GET /api/users/:id/albums/:id/songs:id` - return a song's information
- `PATCH /api/users/:id/albums/:id/songs:id` - edit a song's information
- `DELETE /api/users/:id/albums/:id/songs:id` - delete a song

### `albums`

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out 