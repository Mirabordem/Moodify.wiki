
# API Endpoints 

## users:
    • POST /users (sign up)
    • PATCH /users/id (update profile)

## session:
    • GET /session (retrieve current user)
    • POST /session (log in)
    • DELETE /session (log out)

## albums:
    • GET /albums (albums main page)
    • GET /albums/id (single album page)
    • POST /albums (create album)
    • PATCH /albums/id (update album)
    • DELETE /albums/id (delete album)

## songs:
    • GET /songs/id (song for playback)
    • POST /songs (modal to create song)
    • PATCH /songs/id (update song)
    • DELETE /songs/id (delete song)

## playlists:
    • GET /playlists (playlists main page)
    • GET /playlists/id (single playlist page)
    • POST /playlists (create playlist)
    • PATCH /playlists/id (update playlist)
    • DELETE /playlists/id (delete playlist)

## likes:
    • GET /users/id/likes/ (user likes)
    • POST /users/id/likes/ (create like)
    • DELETE /users/id/likes/:id (delete like)