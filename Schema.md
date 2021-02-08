# Postgres Database Schema

***
### `Users`
***
| Column name | Data type| Description |
| --- | --- | --- |
| id | integer | not null, primary key |
| email	| string |not null, unique |
| session_token | string | not null, unique |
| password_digest | string | not null |
| created_at | datetime	| not null |
| updated_at | datetime	| not null |


* add index for email, unique true
* add index for session token, unique true
***
### `Artists`
***
| Column name | Data type| Description |
| --- | --- | --- |
|id | integer | not null, primary key |
| description | text | not null |

* has many Albums
* has many Songs
***
### `Song`
***
| Column name | Data type| Description |
| --- | --- | --- |
| id | integer | not null, primary key|
| title	| string | not null, unique|
| album_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* belongs to Album
* belongs to Artist through Album
* add index for artist_id
***
### `Album`
***
| Column name | Data type| Description |
| --- | --- | --- |
| id |integer | not null, primary key |
| artist_id |integer | not null, foreign key|
| album_name | string | not null |
| year | integer | not null |
| description |text |not null |
| created_at | datetime | not null|
| updated_at | datetime | not null|

* belongs to Artist
* has many Songs
* add index for album_name

***
### `Playlists`
***
| Column name | Data type| Description |
| --- | --- | --- |
| id | integer | not null, primary key |
| name	| string |not null |
| author_id | string |not null, unique |
| created_at | datetime	| not null |
| updated_at | datetime	| not null |


* add index for name
* add index for author_id

***
### `Playlist Songs`
***
| Column name | Data type| Description |
| --- | --- | --- |
| id | integer | not null, primary key |
| playlist_id| integer |not null, foreign key |
| song_id | integer |not null, foreign key, index |
| created_at | datetime	| not null |
| updated_at | datetime	| not null |

* add index for song_id
* belongs to playlist
* references song








