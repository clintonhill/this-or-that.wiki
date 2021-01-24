## Schema for PostgreSQL using Sequelize ORM

![Schema Image](./thisorthat-schema.png)

### `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashedPassword | string | not null
`createdAt | datetime | not null
`updatedAt` | datetime | not null

### `Topics`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`title` | string | not null
`body` | string | not null
`ownerId` | integer | not null, foreign key
`slug` | string | not null, unique
`createdAt | datetime | not null
`updatedAt` | datetime | not null

### `Answers`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`header` | string | not null
`body` | string |
`topicId` | integer | not null, foreign key
`createdAt | datetime | not null
`updatedAt` | datetime | not null

### `IPs`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | serial | not null, primary key
`ipAddress` | string | not null, unique
`createdAt | datetime | not null
`updatedAt` | datetime | not null

### `Votes`

Column Name | Data Type | Details
----------- | --------- | -------
`ipId` | integer | not null, foreign key
`answerId` | integer | not null, foreign key
`createdAt | datetime | not null
`updatedAt` | datetime | not null
