
# Users
| Column name | Data Type       | details |
| -------------   |:-------------:| -----|
| `id`            | integer      | not null, primary key |
| `first_name`    | string       | not null|
| `email`         | string       | not null, unique|
| `city`         | string       | not null|
| `can_host`       | Boolean      | not null,indexed|
| `session_token` | string       | not null,indexed, unique|
| `password_digest` | string      | not null|

* is_host is a boolean indicating if a user can create an event or not, it will default to false

# Event

| Column name | Data Type       | details |
| -------------   |:-------------:| -----|
| `id`            | integer       | not null, primary key |
| `host_id`       | integer       | not null, indexed, foreign key |
| `date`          | date          | not null, indexed|
| `city`          | string        | not null, indexed|
| `state`         | string        | not null, indexed|
| `address`       | string        | not null, indexed|
| `time`          | time        | not null, indexed|
| `spots`         | integer       | not null, indexed|
| `description`| string     | not null|

* host_id references the `users` table

# Attendees Join Table
| Column name     | Data Type       | details |
| -------------   |:-------------:| -----|
| `id`            | integer       | not null, primary key |
| `event_id`      | integer       | not null, foreign key, indexed |
| `user_id`       | integer       | not null, foreign key, indexed |