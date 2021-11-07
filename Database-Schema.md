# Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | varchar   | primary key, not null |
| email          | varchar   | not null              |
| hashedPassword | varchar   | not null              |

# Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| username    | varchar   | foreign key, not null |
| imageId     | integer   | foreign key, not null |
| comment     | text      | not null              |
- userId references users table
- imageId references images table
- username references users table

# Albums

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| title       | varchar   | not null              |
- userId references users table

# Images

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| albumId     | integer   | foreign key           |
| imageUrl    | varchar   | not null              |
| imageTitle  | varchar   |                       |
| content     | text      |                       |
- userId references users table
- albumId references albums table
