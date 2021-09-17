# Postgres Database Schema

## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, index, unique   |
| password_digest | string    | not null                  |
| session_token   | string    | not null, index, unique   |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


