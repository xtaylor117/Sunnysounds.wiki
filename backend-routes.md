Sidenote- I was thinking album should be nested under users, but since a song can either be a Single or part of an Album, it doesn't necessarily need to be nested under the album route? But then I'm not sure what the route would be to get to a specific song in an album...?

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed songs AND albums for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `songs`
+ `GET /api/songs` - returns users songs (filtered by `data`/`params`)
+ `GET /api/songs/:id` - returns song
+ `POST /api/songs` - creates a song
+ `PATCH /api/songs/:id` - edit a song
+ `DELETE /api/songs/:id` - remove a song

### `albums` (Should this be nested under user?)
+ `GET /api/albums` - returns users albums (filtered by `data`/`params`)
+ `GET /api/albums/:id` - returns album
+ `POST /api/albums` - creates a album
+ `PATCH /api/albums/:id` - edit a album
+ `DELETE /api/album/:id` - remove a album

### `comments`
+ `POST /api/songs/:song_id/comments` - commment on a song
+ `DELETE /api/chirps/:song_id/comments` - remove comment from a song