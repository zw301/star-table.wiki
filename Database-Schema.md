Database Schema

### user
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| username      | string        | not null, indexed, unique |
| email         | string        | not null, indexed, unique |
| first_name    | string        | not null         |
| last_name     | string        | not null       |
|password_digest| string        | not null             |
|session_token  | string        | not null             |


### restaurant
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| owner_id      | integer       | not null, foreign key|
| name          | string        | not null, indexed    |
| address       | string        | not null             |
| star          | integer       | not null             |
| city          | string        | not null             |
| zipcode       | string        | not null             |
| phone         | string        | not null             |
| open_time     | string        | not null             |
| close_time    | string        | not null             |
| cuisine       | string        | not null             |
| rating        | integer       |             |
|num_of_rating  | integer       |             |
|num_of_review  | integer       |             |

### photo
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | string        |   not null, primary key  |
|url            | integer       |  not null  |
|restaurant_id  | integer       | not null, foreign key (references restaurant), index|
- belongs_to a restaurant

### reservation
| Column Name   | Data Type   |        Requires      |
| :------------- |:-------------| :--------------------|
| id            | integer       | not null, primary key|
| user_id       | integer       | not null, foreign key|
| restaurant_id | string        | not null, indexed    |
|time           | string       | not null             |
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
| restaurant_id | integer       | not null             |
| rating        | integer       | not null             |
| comment       | text          |             |