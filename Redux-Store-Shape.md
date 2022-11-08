## Redux Store
```
store = {
  session: {},
  songs: {
    [songId]: {
      songData,
    },
    optionalOrderedList: [],
    singleSong: {
      songData,
      User: {
        userData,
      },
    },
  },
  comments: {
    [commentId]: {
      commentData,
      User: {
        userData,
      },
    },
    optionalOrderedList: [],
  },
  playlists: {
    [playlistId]: {
      playlistData,
    },
    optionalOrderedList: [],
  },
};
```
