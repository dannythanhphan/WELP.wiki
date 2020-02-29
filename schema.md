# Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
## `business`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| name           | string    | not null              |
| categories     | string    | not null              |
| business_phone | integer   | not null, unique      |
| url            | string    | unique                |
| city           | string    | not null              |
| state          | string    | not null              |
| street_address | string    | not null              |
| zip_code       | integer   | not null              |
| email          | string    | not null              |
| lat            | integer   |                       |
| long           | integer   |                       |
| owner_id       | integer   | not null, unique      |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
* index on `owner_id`
## `review`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `business_id` | integer   | not null, indexed, foreign_key |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `rating`      | integer   | not null                       |
| `body`        | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* business_id references `business`
* user_id references `users`