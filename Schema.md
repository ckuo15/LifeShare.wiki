# users

| Column Name     | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id              | integer | not null, primary key |
| username        | string  | not null, indexed, unique|
| email           | string  | not null, indexed, unique |
| fullname        | string  | not null |
| password_digest | string  | not null |
| session_token   | string  | not null, indexed, unique |
| created_at      | datetime| not null |
| updated_at      | datetime| not null |

# posts

| Column Name     | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id            | integer | not null, primary key |
| body          | string  | not null|
| liker_id      | integer  | not null|
| comment_id    | integer  | not null|
| author_id     | integer  | not null, indexed, unique |
| created_at    | datetime| not null |
| updated_at    | datetime| not null |


# likes

| Column Name     | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id             | integer | not null, primary key |
| user_id        | integer | not null, indexed, unique|
| post_id        | integer | not null, indexed, unique |
| created_at     | datetime| not null |
| updated_at     | datetime| not null |

# comments

| Column Name     | Data Type          | Details  |
| ------------- |:-------------:| -----:|
| id             | integer | not null, primary key |
| body           | string | not null |
| user_id        | integer | not null, indexed, unique|
| post_id        | integer | not null, indexed, unique |
| created_at     | datetime| not null |
| updated_at     | datetime| not null |