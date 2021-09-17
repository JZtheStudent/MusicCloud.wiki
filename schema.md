# Postgres Database Schema

## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique   |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique   |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## song
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| album_id    | integer   | not null, indexed, foreign_key |
| artist_id   | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


## album
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| artist_id   | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## playlist
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| owner_id    | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## song_like
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| liker_id    | integer   | not null, indexed, foreign_key |
| song_id     | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## playlist_like
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| liker_id    | integer   | not null, indexed, foreign_key |
| playlist_id | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## album_like
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| liker_id    | integer   | not null, indexed, foreign_key |
| album_id    | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |





