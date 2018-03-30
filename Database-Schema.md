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
| address       | string        | not null             |
|city           | string        | not null             |
|open_time      | integer       | not null             |
|close_time     | integer       | not null             |
|type           | string        | not null             |
|images         | text          | not null             |
|rating         | integer       | not null             |


### reservation
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| user_id       | integer       | not null, foreign key|
| restaurant_id | string        | not null, indexed    |
|time           | integer       | not null             |
|date           | string        | not null             |
|seats          | integer       | not null             |

### favorite
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| user_id       | integer       | not null             |
| restaurant_id | integer       | not null             |

### review
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| user_id       | integer       | not null, foreign key|
| restaurant_id | integer       | not null, foreign key|
| reservation_id| integer       | not null, foreign key|
| restaurant_id | integer       | not null             |
|        rating | integer       | not null             |
|       comment | text          | not null             |