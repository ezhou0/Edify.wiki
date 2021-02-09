# Frontend Routes
## Root
* Root
  * App
    * Modal - for playlist creation
    * NavBar
    * SideBar
    * Footer - for song player
    * (Main Components)

## Main Components
* `/` - user directed here if not signed in
  * `Splash`  
* `/login` - user login page, also has redirects to `/` and `/signup`
  * `SessionForm`
* `/signup` - user signup page, also has redirects to `/` and `/login`
  * `SessionForm`
* `/home` - user is redirected here after login or signup
  * `SongIndex`
    * `SongIndexItem`
* `/users/playlists/:playlistId` - show playlists
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/users/playlists/:playlistId/edit` - update playlist
  * `PlaylistShow`
    * `SongsIndex`
      * `SongsIndexItem`
* `/artists/:artistId` - artist profile
  * `ArtistShow`
* `/albums/:albumId` - artist album
  * `AlbumShow`
