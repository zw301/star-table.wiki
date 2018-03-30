Database Schema

### user
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| username      | string        | not null, indexed, unique |
| email         | string        | not null, indexed, unique |
|password_digest| string        | not null             |
|session_token  | string        | not null             |


### restaurant
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| owner_id      | integer       | not null, foreign key|
| name          | string        | not null, indexed    |
| address        | string       | not null             |
|city| string        | not null             |
|about  | string        | not null             |
|about  | string        | not null             |