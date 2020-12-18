
#Postgres Database Schema

## `users`


| column name     | data type | details                   |
|:-----------------|:-----------:|:---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `movies`

| column name | data type | details               |
|-------------:|:-----------:|:-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `description` | text      |                       |
| `rating`      | string    | not null              |
| `director`    | string    | not null              |
| `video_url`   | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- index on `title`
- index on `rating`
- index on `director`

## `my list`

| column name | data type | details                        |
|-------------:|:-----------:|:--------------------------------|
| `user_id`     | integer   | not null, indexed, foreign key |
| `movie_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `movie_id` references `movies`
- index on `user_id`
- index on `movie_id`

## `genres`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre       | string    | not null              |

## `movie genres`

| column name | data type | details                        |
|-------------:|:-----------:|:--------------------------------|
| `genre_id`    | integer   | not null, indexed, foreign key |
| `movie_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `genre_id` references `genres`
- `movie_id` references `movies`
- index on `genre_id`
- index on `movie_id`
