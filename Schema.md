## User 
| Column name      | Data type | Details |
| :-----------: | :-----------: | :-----------: |
| id      | integer       | not null, primary key       |
| name   | string        | not null, indexed, unique       |
| email   | string        | not null, indexed, unique       |
| password_digest   | string        | not null     |
| session_token   | string        | not null, indexed, unique       |