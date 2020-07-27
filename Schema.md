## `user`
| column name      | data type | details |
| :-----------: | :-----------: | :-----------: |
| `id`      | integer       | not null, primary key       |
| `name`   | string        | not null, indexed, unique       |
| `email`   | string        | not null, indexed, unique       |
| `password_digest`   | string        | not null     |
| `session_token`   | string        | not null, indexed, unique       |
| `created_at`   | datetime        | not null     |
| `updated_at`   | datetime        | not null       |
- a `user` has many `events`
- a `host` has one `event`

## `event` 
| column name      | data type | details |
| :-----------: | :-----------: | :-----------: |
| `id`      | integer       | not null, primary key       |
| `location_id`   | integer        | not null, indexed       |
| `host_id`   | integer        | foreign key, indexed     |
| `participant_id`   | integer        | foreign key, indexed     |
| `date`   | datetime        | not null     |
| `time`   | datetime        | not null       |
| `created_at`   | datetime        | not null     |
| `updated_at`   | datetime        | not null       |
- `host_id` references user
- `participant_id` references user
- `location_id` references location

## `location` 
| column name      | data type | details |
| :-----------: | :-----------: | :-----------: |
| `id`      | integer       | not null, primary key       |
| `name`   | string        | not null     |
| `address`   | string        | not null      |
| `city`   | string        | not null     |
| `created_at`   | datetime        | not null     |
| `updated_at`   | datetime        | not null       |
- a `location` has many events


## `event_participants` (join) 
| column name      | data type | details |
| :-----------: | :-----------: | :-----------: |
| `id`      | integer       | not null, primary key       |
| `event_id`   | integer        | not null, foreign key, indexed     |
| `user_id`   | integer        | not null, foreign key, indexed      |
| `created_at`   | datetime        | not null     |
| `updated_at`   | datetime        | not null       |

- `event_id` references event
- `user_id` references user
