# Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userName       | varchar   | not null              |
| email          | varchar   | not null              |
| hashedPassword | varchar   | not null              |

# Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| imageId     | integer   | foreign key, not null |
| comment     | text      | not null              |

# Albums

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| title       | varchar   | not null              |

