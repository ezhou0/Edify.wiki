## HTML
    `GET / StaticPagesController#root`
## API Endpoints
### users
    `POST /api/users` - sign up
### session
    `POST /api/session` - log in
    `DELETE /api/session` - log out
### playlists
    `GET /api/playlists/:id` - returns playlist
    `POST /api/playlists` - creates a playlist
    `PATCH /api/playlists/:id` - edit a playlist
    `DELETE /api/playlists/:id` - remove a playlist
### artists
    `GET /api/artists` - returns relevant artist
    `GET /api/artists/:id` - returns artist
### albums
    `GET s/api/albums/:id` - returns album
### playlist_songs
    `POST /api/playlistsongs` - adds a song to playlist
    `DELETE /api/playlistsongs/:id` - remove a song from playlist
### follows
    `POST /api/follows - follow an artist or user
    `DELETE /api/follows/:id - unfollow an artist or user



