### `Database Schema`
***

![](https://github.com/taylor-b-02/Remember-The-Milk/blob/main/drawSQL-export-2021-08-20_11_26.png)

***

### [Interactive Schema](https://drawsql.app/aurata/diagrams/remember-the-milk)

## `Users`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | not null, primary key    |
| username    | string    | not null, unique         |
| age         | smallInt  | not null                 |
| email       | string    | not null, unique         |
| password    | string    | not null                 |
| weight      | int       | not null                 |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |

* `unique: true`

## `Extra Owners`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| extraOwnerId | integer   | not null, foreign key |
| listId       | integer   | not null, foreign key |

* `extraOwnerId` references `Users` table
* `listId` references `Lists` table

## `Tasks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| isComplete  | boolean   | not null              |
| description | string    | not null              |
| userId      | integer   | not null, foreign key |
| listId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `userId` references `Users` table
* `listId` references `Lists` table

## `Lists`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | string    | not null              |
| ownerId      | integer   | not null, foreign key |

* `ownerId` references `Users` table
