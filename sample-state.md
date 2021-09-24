```js

{
  entities: {
    users: {
      69: {
        id: 69,
        username: 'SheckWesIsCool',
        email: 'mobamba@gmail.com'
      },
      420: {
        id: 420,
        username: 'SnoopDawgBlazesIt',
        email: 'itzlit420@hotmail.com'
      }
    }
    songs: {
      1: {
        id: 1,
        name: 'Love Story',
        albumId: 1,
        artistId: 1
      },
      2: {
        id: 2,
        name: 'Beautiful Creatures',
        albumId: 2,
        artistId: 2
      }
    },
    albums: {
      1: {
        id: 1,
        name: 'Fearless',
        artistId: 1
      },
      2: {
        id: 2,
        name: 'Awake',
        artistId: 2
      }
    },
    playlists: {
      1: {
        id: 1,
        name: 'EDM',
        ownerId: 3,
        songIds: [2, 3, 4]
      }
      2: {
        id: 2,
        name: 'HipHop',
        ownerId: 5,
        songIds: [10, 11, 12]
      }
    },
    songLikes: {
      1: {
        id: 1,
        likerId: 2,
        songId: 40
      }
      2: {
        id: 2,
        likerId: 40,
        songId: 2
      }
    },
    playlistLikes: {
      1: {
        id: 1,
        likerId: 2,
        playlistId: 40
      }
      2: {
        id: 2,
        likerId: 40,
        playlistId: 2
      }
    },
    albumLikes: {
      1: {
        id: 1,
        likerId: 2,
        albumId: 40
      }
      2: {
        id: 2,
        likerId: 40,
        albumId: 2
      }
    }
  },
  ui: {
    songPlaying: true/false,
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["incorrect username/password combination"],
    createSongForm: ["Song title cannot be blank", "No song file uploaded"]
  },
  session: { currentUserId: 25}

}


```