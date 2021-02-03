{  
    entities: {

        playlists: {
          1: {
            id: 1,
            name: "happy songs",
            authorId: 11,
          },
          2: {
            id: 2,
            body: "sad songs :(",
            authorId: 25,
          },
          3: {
            id: 3,
            body: "top hits whaddup",
            authorId: 11,
          }
    },
    users: {
      11: {
        id: 11,
        username: "Jim McJim",       
      },
      25: {
        id: 25,
        username: "Bobby Blue"
      }
    },
  },
  songs: {
      50: {
        id: 50,
        title: "no hesitation",
        albumId: 6 Unusual
      },
      51: {
        id: 51,
        title: "Run",
        albumId: 7,
      },
      52: {
        id: 3,
        title: "know",
        albumId: 8,
      }
    },
    Album: {
      6: {
        id: 6,
        albumName: "Unusual",
        artistId: 999,
        yr: 2019
        description: "a strange song"
      },
      7: {
        id: 7,
        albumName: "Run",
        artistId: 998,
        yr: 2015
        description: "an international song"
      },
      8: {
        id: 8,
        albumName: "Stay",
        artistId: 997,
        yr: 2016
        description: "a chill vibe"
      }
    },
    Artist: {
      999: {
        id: 999,
        name: "Marian Hill",
        description: "a singer"
      },
      998: {
        id: 7,
        name: "Lee Jin Ah, Gray",
        description: "a duo"
      },
      997: {
        id: 8,
        name: "Syd",
        description: "an artist"
      }
    },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    playlistCreation: [""Invalid name"]
  },
  session: { currentUserId: 25 }
}

{
    entities: {
        authors : { byId : {}, allIds : [] },
        books : { byId : {}, allIds : [] },
        authorBook : {
            byId : {
                1 : {
                    id : 1,
                    authorId : 5,
                    bookId : 22
                },
                2 : {
                    id : 2,
                    authorId : 5,
                    bookId : 15,
                },
                3 : {
                    id : 3,
                    authorId : 42,
                    bookId : 12
                }
            },
            allIds : [1, 2, 3]

        }
    }
}