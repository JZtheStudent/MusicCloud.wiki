# HTML
    - `GET /StaticPagesController#root`

# API Endpoints

## users
- `GET /api/users` - returns the user information of songs/playlists
- `POST /api/users` - sign up

## session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

## songs
- `GET /api/songs` - returns relevant songs (filtered by data/params)
- `GET /api/songs/:id` - returns a song
- `POST /api/songs` - creates a song
- `PATCH /api/songs/:id` - edit a song
- `DELETE /api/songs/:id` - remove a song

## albums
- `GET /api/albums` - returns relevant albums (filtered by data/params)
- `GET /api/albums/:id` - returns an album
- `POST /api/albums` - creates an album
- `PATCH /api/albums/:id` - edit an album
- `DELETE /api/albums/:id` - remove an album

## playlists
- `GET /api/playlists` - returns relevant songs (filtered by data/params)
- `GET /api/playlists/:id` - returns a playlist
- `POST /api/playlists` - creates a playlist
- `PATCH /api/playlists/:id` - edit a playlist
- `DELETE /api/playlists/:id` - remove a playlist

## song_likes
- `POST /api/song_likes` - like a song
- `DELETE /api/song_likes/:id` - unlike a song

## album_likes
- `POST /api/album_likes` - like an album
- `DELETE /api/album_likes/:id` - unlike an album

## song_likes
- `POST /api/playlist_likes` - like a playlist
- `DELETE /api/playlist_likes/:id` - unlike a playlist


