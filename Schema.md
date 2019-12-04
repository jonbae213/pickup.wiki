# users

***
| column name     | data type | details           |
|-----------------|-----------|-------------------|
| id        | integer    | not null, primary key          |
| fullname        | string    | not null          |
| email           | string    | not null, indexed |
| session_token   | string    | not null, indexed |
| password_digest | string    | not null          |
| about_me        | text      | not required      |

***
# communities

***
| column name | data type | details |
|-------------|-----------|---------|
|        id     | integer          | not null, primary key        |
| name | string | not null, indexed|

***
products

***
| column name | data type | details |
|-------------|-----------|---------|
|    id         |   integer        |not null, primary key         |
| community_id  |  integer  | not null, foreign key        |
|        name     | string          | not null, indexed         |
|   price  | integer | not null |
|   image    | string          | not null        |
| description | text          | not null        |

***
