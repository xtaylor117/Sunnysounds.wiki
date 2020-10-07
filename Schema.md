### artists
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| username        | string    | not null, indexed, unique      |
| email           | string    | not null, indexed, unique      |
| artist_id       | integer   | not null, indexed, foreign key |
| password_digest | string    | not null                       |
| session_token   | string    | not null, indexed, unique      |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* artist_id references artists ( for artists followed association )
* index on artist_id
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### albums
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| artist_id   | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* artist_id references artists
* index on artist_id

### songs
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| title         | string    | not null                       |
| songable_id   | integer   | not null, indexed, polymorphic |
| songable_type | string    | not null, indexed, polymorphic |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* songeable_id will reference both artists and albums
* index on [:songable_id, :songable_type], polymorphic: true

### songs commented
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| song_id     | integer   | not null, indexed, foreign key |
| artist_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* song_id references albums
* artist_id references artists
