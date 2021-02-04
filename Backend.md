## HTML
    `GET / StaticPagesController#root`
## API Endpoints
### users
    `GET /api/users` - returns the users public playlists and recently played artists and follow
    `POST /api/users` - sign up
### session
    `POST /api/session - log in`
    `DELETE /api/session - log out`
### playlist
    `GET /api/playlist - returns relevant playlists`
    `GET /api/playlist/:id - returns playlist`
    `POST /api/playlist - creates a playlist`
    `PATCH /api/playlist/:id - edit a playlist`
    `DELETE /api/playlist/:id - remove a playlist`
### artist
    `GET /api/artist - returns relevant artist`
    `GET /api/artist/:id - returns artist`
### album
    `GET /api/album - returns relevant album`
    `GET /api/album/:id - returns album`
### follows
    `POST /api/follows - follow an artist or user`
    `DELETE /api/follows/:id - unfollow an artist or user`



