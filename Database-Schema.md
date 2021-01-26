Schema for PostgreSQL using Sequelize ORM

![Schema Image](./QuickDBD-GoofyKooks.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`hashedPassword` | binary string | not null
`email` | string | unique
`member_since` | date | not null

* Sequelize `HasMany` association with `Reviews` table
* Sequelize `HasMany` association with `Threads` table

## `SurfBreaks`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null
`country` | string | not null
`state/province` | string | not null
`city` | string | not null
`private` | boolean | not null, default = false
`latitude` | geometry | not null
`longitude` | geometry | not null
`zip_code` | integer | not null
`wave_type` | string | not null

* Sequelize `HasMany` association with `Reviews` table

## `Reviews`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`breakId` | integer | not null, foreign key
`stars` | integer | not null
`session_review` | text | not null
`crowd_size` | integer | not null
`friendly_locals` | boolean | not null
`approximate_time` | datetime | not null

* `userId` references `Users` table
* `breakId` references `SurfBreaks` table
* Sequelize `hasMany` association with `Threads`
* Sequelize `belongsTo` association with `Users` 
* Sequelize `belongsTo` association with `SurfBreaks` 

## `Threads`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`reviewId` | integer | not null, foreign key
`comment` | string | not null

* `userId` references `Users` table
* `reviewId` references `Reviews` table
* Sequelize `belongsTo` association with `Users` 
* Sequelize `belongsTo` association with `Reviews` 
