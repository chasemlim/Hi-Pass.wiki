# Schema

## Users
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Songs
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `artist` | string | not null, indexed |
| `user_id` | integer | not null, indexed, foreign key |
| `genre`| string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Listens
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `song_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `count` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Comments
| Column Name | Data Type | Details |
| -----| ---- | ---------|
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `song_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |