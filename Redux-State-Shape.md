## Redux State Shape

```
store = {
  session: {
    user: {
      id,
      email,
      username,
      firstName,
      lastName
    }
  },
  songs: {
    id: {
      id,
      userId,
      albumId,
      title,
      description,
      url,
      imageUrl,
      createdAt,
      updatedAt,
      comments: []
    },
  },
  artists: {
    id: {
      id,
      username,
      totalSongs,
      totalAlbums
    }
  },
  audioPlayer: {
    currentTrack: {
      id,
      userId,
      albumId,
      title,
      description,
      url,
      imageUrl,
      createdAt,
      updatedAt,
      comments: []
    },
    history: [],
    isPlaying: boolean
  },
  profilePics: {
    username: imgUrl
  }
}

```