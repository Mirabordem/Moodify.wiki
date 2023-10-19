
* /   - LandingPage - GET (AllAlbums (SingleAlbum), Navigation (ProfileButtonModal - username, email, user_playlists, sign_out)), sideBar (home, albums...)
* /login - SessionModal - GET, POST (LoginFormModal)
* /signup - SignUpModal - GET, POST (SignupFormModal)
* /albums - AlbumPage - GET (AllAlbums)
* /albums/:id - AlbumPage - GET (AlbumDetails)
* modal - AlbumModal - POST (AlbumFormModal)
* modal - AlbumEditModal - PATCH (AlbumUpdateModal)
* modal - AlbumsDeleteModal - DELETE (AlbumDeleteModal)
* nested component - SongsListModal - GET (SongsList) - nested in playlists and albums
* modal - SongModal - POST (SongFormModal)
* modal - SongsEditModal - PATCH (SongUpdateModal)
* modal - SongDeleteModal - DELETE (SongDeleteModal)
* /users/:id - ProfileComponent - GET (user_playlists)(SinglePlaylist)
* /playlists/:id - PlaylistComponent - GET (Playlist)
* modal - PlaylistModal - POST (PlaylistFormModal)
* modal - PlaylistEditModal - PATCH (PlaylistUpdateModal)
* modal - PlaylistDeleteModal - DELETE (PlaylistDeleteModal) 