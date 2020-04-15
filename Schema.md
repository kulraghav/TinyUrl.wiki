# Database Schema

## urls
| column name     | data type |                   details |
|-----------------|-----------|--------------------------:|
| hash            | varchar   |     not null, primary key |
| original_url    | string    |                  not null |
| user_id         | integer   |                      null |
| creation_date   | datetime  |                  not null |
| expiration_date | datetime  |                  not null |

* index on hash
* index on user_id

## users
| column name     | data type |                   details |
|-----------------|-----------|--------------------------:|
| user_id         | integer   |     not null, primary key |
| name            | varchar   |                  not null |
| email           | varchar   | not null, indexed, unique |
| last_login      | datetime  |                  not null |

* index on user_id
* index on email
