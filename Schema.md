# Schema

## `users`
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
-----------------------------------------------------------
- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- users can have many songs (songs they upload)
- users can have many listens (songs they listen to)
- users can have many comments (comments they make)
-----------------------------------------------------------

## `songs`
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `artist` | string | not null, indexed |
| `user_id` | integer | not null, indexed, foreign key |
| `genre`| string | not null, indexed |
| `description` | text | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
-----------------------------------------------------------
- index on title, artist, user_id, genre
- a song has many listens
- a song has many comments
- a song belongs to a user
- has total listens through listens
-----------------------------------------------------------

## `listens`
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `song_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `count` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
-----------------------------------------------------------
- index on song_id, user_id
- a listen belongs to a song
- a listen belongs to a user
-----------------------------------------------------------

## `comments`
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `song_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
-----------------------------------------------------------
- index on user_id, song_id
- a comment belongs to a song
- a comment belongs to a user