# **Aperture Schema**
<br>

## `Users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

<br>

## `Photos`

| column name     | data type | details                       |
|-----------------|-----------|-------------------------------|
| id              | integer  | not null, primary key         |
| title           | string    | not null, indexed             |
| location        | string    | optional                      |
| description     | string    | optional                      |
| photographer_id | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

* index on title
* index on location
* index on photographer_id
