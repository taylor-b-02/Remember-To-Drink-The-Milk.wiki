### Database Schema
***

![](https://github.com/taylor-b-02/Remember-The-Milk/blob/main/drawSQL-export-2021-08-20_11_26.png)

***

### [Interactive Schema](https://drawsql.app/aurata/diagrams/remember-the-milk)

## Users
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | not null, primary key    |
| username    | varchar   | not null, unique         |
| age         | smallInt  | not null                 |
| email       | varchar   | not null,indexed, unique |
| password    | varchar   | not null                 |
| weight      | int       | not null                 |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |
* index on email, unique: true

## Extra Owners
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| extraOwnerId | integer   | not null, foreign key |
| listId       | integer   | not null, foreign key |

## Tasks
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| isComplete  | boolean   | not null              |
| message     | string    | not null              |
| userId      | integer   | not null, foreign key |
| listId      | integer   | not null, foreign key |

## Lists
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | varchar   | not null              |
| ownerId      | integer   | not null, foreign key |