# Postgres Database Schema

***
### `users`
***
| column name | data type| description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username`| string |not null, unique, indexed |
| `email` | string |not null, unique, indexed |
| `session_token` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* add index for `:username`, `unique: true`
* add index for `:email`, `unique: true`
* add index for session token, unique true
***
### `artists`
***
| column name | data type| description |
| --- | --- | --- |
|`id` | integer | not null, primary key |
| `name` | string | not null, indexed|
| `description` | text | not null |

* add index for `:name`
***
### `song`
***
| column name | data type| description |
| --- | --- | --- |
| `id` | integer | not null, primary key|
| `title` | string | not null, unique, indexed|
| `album_id` | integer | not null, foreign key, indexed|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* add index for `:title`
* `:album_id` references `album`
* add index for `:album_id`, `unique: true`

***
### `album`
***
| column name | data type| description |
| --- | --- | --- |
| `id` |integer | not null, primary key |
| `artist_id` |integer | not null, foreign key, indexed|
| `album_name` | string | not null, indexed |
| `year` | integer | not null |
| `description` |text |not null |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* `:artist_id` references `artist`
* add index for `:artist_id`, `unique: true`
* add index for `album_name`

***
### `playlists`
***
| column name | data type| description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name`	| string |not null, indexed |
| `author_id` | string |not null, unique, indexed |
| `created_at` | datetime	| not null |
| `updated_at` | datetime	| not null |


* add index for `:name`
* `:author_id` references `:user`
* add index for `:author_id`

***
### `playlist_songs`
***
| column name | data type| description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `playlist_id`| integer |not null, foreign key, indexed |
| `song_id` | integer |not null, foreign key, indexed |
| `created_at` | datetime	| not null |
| `updated_at` | datetime	| not null |

* `:song_id` references `song`
* add index for `:song_id`, `unique: true`
* `:playlist_id` references `playlist`
* add index for `:playlist_id`, `unique: true`










