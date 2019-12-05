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
# products

***
| column name | data type | details |
|-------------|-----------|---------|
|    id         |   integer        |not null, primary key         |
| community_id  |  integer  | not null, foreign key        |
|        name     | string          | not null, indexed         |
|   price  | integer | not null |
|   image    | string          | not null        |
| deadline | date | not null |
| description | text          | not null        |

***
# usercommunities

***
| column name | data type | details |
|-------------|-----------|---------|
|   id          | integer          |not null, primary key         |
|     community_id        |   integer        |    not null, foreign key     |
|       user_id      |    integer       |   not null, foreign key     |
* add index to user_id and community_id and add uniqueness so a user can't subscribe to a community twice
***
# userproducts

***

| column name | data type | details |
|-------------|-----------|---------|
|   id   | integer          |not null, primary key                   |
|  product_id  |  integer         |  not null, foreign key                 |
|         user_id | integer          | not null, foreign key                  |
* add index to user_id and product_id and add uniqueness so a user can't save a product to profile twice
***
# reviews

***
| column name | data type | details |
|-------------|-----------|---------|
|   id   | integer          |not null, primary key                   |
|  product_id  |  integer         |  not null, foreign key                 |
|         user_id | integer          | not null, foreign key                  |
| body | text          | not null                 |
| stars | integer          | not null, from 1 to 5 |
