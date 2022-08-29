## Redux State Shape
Watch out for the hidden array!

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
      updatedAt
    },
    current: {
      id,
      userId,
      albumId,
      title,
      description,
      url,
      imageUrl,
      createdAt,
      updatedAt,
      Artist: {
        id,
        username
      },
      Album: {
        id,
        title,
        imageUrl
      },
      comments: [
        {
          id,
          userId,
          body,
          songId,
          createdAt,
          updatedAt
        }
      ]
    }
  },
  artists: {
    id: {
      id,
      username,
      totalSongs,
      totalAlbums
    }
  }
}

```