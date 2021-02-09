```javascript
 { 
   entities: {
      users: {
          11: {
            id: 11,
            username: "Jim McJim"    
          },
          25: {
            id: 25,
            username: "Bobby Blue"
          }
         },

      songs: {
          50: {
            id: 50,
            title: "no hesitation",
            albumId: 6
          },
          51: {
            id: 51,
            title: "Run",
            albumId: 7
          },
          52: {
            id: 3,
            title: "know",
            albumId: 8
          }
         },

      albums: {
          6: {
            id: 6,
            albumName: "Unusual",
            artistId: 999,
            yr: 2019,
            description: "a strange song",
            albumUrl: "albumcovers.com/index/1"
          },
          7: {
            id: 7,
            albumName: "Run",
            artistId: 998,
            yr: 2015,
            description: "an international song",
            albumUrl: "albumcovers.com/index/2"
          },
          8: {
            id: 8,
            albumName: "Stay",
            artistId: 997,
            yr: 2016,
            description: "a chill vibe",
            albumUrl: "albumcovers.com/index/3"
          }
      },

      artists: {
          999: {
            id: 999,
            name: "Marian Hill",
            description: "a singer",
            artistUrl: "artistpictures.com/index/1"
          },
          998: {
            id: 7,
            name: "Lee Jin Ah, Gray",
            description: "a duo",
            artistUrl: "artistpictures.com/index/2"
          },
          997: {
            id: 8,
            name: "Syd",
            description: "an artist",
            artistUrl: "artistpictures.com/index/3"
          }
      },

      playlists: {
          1: {
            id: 1,
            name: "happy songs",
            authorId: 11
          },
          2: {
            id: 2,
            body: "sad songs :(",
            authorId: 25

          },
          3: {
            id: 3,
            body: "top hits whaddup",
            authorId: 11
          }
      },

      playlistSongs: {
          27: {
            id: 27,
            playlist_id: 1,
            song_id: 50,
          },
          34: {
            id: 34,
            playlist_id: 1,
            song_id: 51,
          }
      }
      },
      ui: {
        modal: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"]
      },
      session: { 
        currentUserId: 25,
        currentSongId: 51
      }
   }
```
