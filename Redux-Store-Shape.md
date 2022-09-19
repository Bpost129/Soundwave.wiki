## Redux Store
```
store = {
  session: {},
  allSongs: {
    [songId]: {
      songData,
    },
    optionalOrderedList: [],
  },
  singleSong: {
    songData,
    User: {
      userData,
    },
  },
  songComments: {
    [commentId]: {
      commentData,
      User: {
        userData,
      },
    },
    optionalOrderedList: [],
  },
  allPlaylists: {
    [playlistId]: {
      playlistData,
    },
    optionalOrderedList: [],
  },
};
```
