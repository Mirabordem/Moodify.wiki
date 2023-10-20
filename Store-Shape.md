# Option 1:

```js
store = {
    session: {
         userId: {
            username,
            email,
            usersPlaylists: [playlistIds]
            usersAlbums: [albumIds]
            likedSongs: [songIds]
         }
    },
    albums: {
        [albumId]: {
            id,
            title,
            releaseDate,
            coverImage,
            userOwner,
            album_songs: [songIds]
        }
    },
    playlists: {
        [playlistId]: {
            id,
            name, 
            coverImageUrl,
            description,
            userId,
            songsOnPlaylist: [songIds]
        },
    },
    songs : {
        [songId]: {
            id,
            name,
            albumId,
            trackNumber,
            audioUrl,
            songLength
            playlists_with_song: [playlistIds] (optional)
            likers: [userIds] (very optional)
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