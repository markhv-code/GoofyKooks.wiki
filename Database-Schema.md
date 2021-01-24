Schema for PostgreSQL using Sequelize ORM

![Schema Image](./QuickDBD-GoofyKooks.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`user_id` | integer | not null, primary key
`username` | string | not null, unique
`hashedPassword` | binary string | not null
`email` | string | unique
`member_since` | date | not null

* Sequelize `belongsToMany` association with `Reviews` table

## `Surf_Breaks`

Column Name | Data Type | Details
----------- | --------- | -------
`break_id` | integer | not null, primary key
`name` | string | not null
`country` | string | not null
`state/province` | string | not null
`city` | string | not null
`private` | boolean | not null, default = false
`latitude` | geometry | not null
`longitude` | geometry | not null
`zip_code` | integer | not null
`wave_type` | string | not null

* Sequelize `belongsToMany` association with `Reviews` table

## `Reviews`

Column Name | Data Type | Details
----------- | --------- | -------
`review_id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`break_id` | integer | not null, foreign key
`stars` | integer | not null
`session_review` | text | not null
`crowd_size` | integer | not null
`friendly_locals` | boolean | not null
`approximate_time` | datetime | not null
`comments` | text | nullable

* `user_id` references `Users` table
* `break_id` references `Surf_Breaks` table
* Sequelize `hasOne` association with `Users` 
* Sequelize `hasOne` association with `Surf_Breaks` 

