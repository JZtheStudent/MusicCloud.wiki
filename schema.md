# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique   |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username`, unique: true
- index on `email`, unique: true
- index on `session_token`, unique: true



## `songs`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null,                 |
| `album_id`    | integer   | not null, indexed, foreign_key |
| `artist_id`   | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

- `album_id` references `albums`
- `artist_id` references `users`
- index on `album_id`
- index on `artist_id`


## `albums`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, |
| `artist_id`   | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

- `artist_id` references `users`
- index on `artist_id`

## `playlists`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null,                 |
| `owner_id`    | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

- `owner_id` references `users`
- index on `owner_id` 


## `song_likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `liker_id`    | integer   | not null, indexed, foreign_key |
| `song_id`     | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `liker_id` references `users`
- `song_id` references `songs`
- index on `liker_id`
- index on `song_id`

## `playlist_likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `liker_id`    | integer   | not null, indexed, foreign_key |
| `playlist_id` | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `liker_id` references `users`
- `playlist_id` references `playlists`
- index on `liker_id`
- index on `playlist_id`

## `album_likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `liker_id`    | integer   | not null, indexed, foreign_key |
| `album_id`    | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `liker_id` references `users`
- `album_id` references `albums`
- index on `liker_id`
- index on `album_id`




