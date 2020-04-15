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