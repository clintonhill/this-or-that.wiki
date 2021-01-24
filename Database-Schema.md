## Schema for PostgreSQL using Sequelize ORM

![Schema Image](./thisorthat-schema.png)

### `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashedPassword` | string | not null
`createdAt` | datetime | not null
`updatedAt` | datetime | not null

* Sequelize `hasMany` `Topic` association

### `Topics`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`title` | string | not null
`body` | string | not null
`ownerId` | integer | not null, foreign key
`slug` | string | not null, unique
`createdAt` | datetime | not null
`updatedAt` | datetime | not null

* `ownerId` references `Users` table
* Sequelize `belongsTo` `User` association
* Sequelize `hasMany` `Answer` association

### `Answers`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`header` | string | not null
`body` | string |
`topicId` | integer | not null, foreign key
`createdAt` | datetime | not null
`updatedAt` | datetime | not null

* `topicId` references `Topics` table
* Sequelize `belongsTo` `Topics` association
* Sequelize `belongsToMany` `IPs` through `Vote` association

### `IPs`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`ipAddress` | string | not null, unique
`createdAt` | datetime | not null
`updatedAt` | datetime | not null

* Sequelize `belongsToMany` `Answers` through `Vote` association

### `Votes`

Column Name | Data Type | Details
----------- | --------- | -------
`ipId` | integer | not null, foreign key
`answerId` | integer | not null, foreign key
`createdAt` | datetime | not null
`updatedAt` | datetime | not null

* `ipId` references `IPs` table
* `answerId` references `Answers` table
