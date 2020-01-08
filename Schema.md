
# Users
| Column name | Data Type       | details |
| -------------   |:-------------:| -----|
| `id`            | integer      | not null, primary key |
| `Username`      | string       | not null, unique, indexed |
| `first_name`    | string       | not null|
| `last_name`     | string       | not null|
| `email`         | string       | not null, unique|
| `phone_number`  | string       | not null, unique|
| `description`   | text         | not null|
| `can_host`       | Boolean      | not null,indexed|
| `session_token` | string       | not null,indexed, unique|
| `password_digest` | string      | not null|

* is_host is a boolean indicating if a user can create an event or not, it will default to false

# Event

| Column name | Data Type       | details |
| -------------   |:-------------:| -----|
| `id`            | integer       | not null, primary key |
| `host_id`       | integer       | not null, indexed |
| `date`          | date          | not null, indexed|
| `city`          | string        | not null, indexed|
| `state`         | string        | not null, indexed|
| `address`       | string        | not null, indexed|
| `attendee_id`   | integer       | not null|
| `event_description`| string     | not null|

* host_id references the `users` table

# Attendees Join Table
| Column name     | Data Type       | details |
| -------------   |:-------------:| -----|
| `id`            | integer       | not null, primary key |
| `event_id`      | integer       | not null, primary key, indexed |
| `user_id`       | integer       | not null, primary key, indexed |