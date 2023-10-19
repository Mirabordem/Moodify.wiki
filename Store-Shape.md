# Option 1:

```js
store = {
    session: {},
    albums: {
        [albumId]: {
            id,
            title,
            releaseDate,
            coverImage,
            userOwner,
        }
    },
    playlists: {
        [playlistId]: {
            id,
            name,
            coverImage,
            userId,
            songIds: [1, 3, 5, 6, 9, 34, 81, 92]
        }
    },
    likes: {
        songIds: [1, 3, 5, 6, 9, 34, 81, 92]
    },
    songs : {
        [songId]: {
            name,
            albumId,
            trackNumber,
            audioUrl,
            songLength
        }
    }
}
```

# Option 2:

```js
store = {
    session: {},
    albums: {
        [albumId]: {
            id,
            title,
            releaseDate,
            coverImage,
            userOwner,
            songs : {
                [songId]: {
                    name,
                    albumId,
                    trackNumber,
                    audioUrl,
                    songLength
                }
            }
        }
    },
    playlists: {
        [playlistId]: {
            id,
            name,
            coverImage,
            userId,
            songs : {
                [songId]: {
                    name,
                    albumId,
                    trackNumber,
                    audioUrl,
                    songLength
                }
            }
        }
    },
    likes: {
        [songId]: {
            name,
            albumId,
            trackNumber,
            audioUrl,
            songLength
        }
    }

}
```