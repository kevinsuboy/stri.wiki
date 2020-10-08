# Postgres Database Schema
## users
| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| id                    | integer   | not null, primary key     |
| username              | string    | not null, indexed, unique |
| email                 | string    | not null, indexed, unique |
| password_digest       | string    | not null                  |
| session_token         | string    | not null, indexed, unique |
| created_at            | datetime  | not null                  |
| updated_at            | datetime  | not null                  |

## routes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | string    | not null              |
| distance    | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## activities
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| sport       | string    | not null              |
| title       | string    | not null              |
| description | string    | not null              |
| distance    | integer   | not null              |
| date        | date      | not null              |
| duration    | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| route_id    | integer   | optional, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

