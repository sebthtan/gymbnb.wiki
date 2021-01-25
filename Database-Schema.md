Schema for PostgresQl using Sequelize ORM

[[https://github.com/sebthtan/gymbnb/blob/main/images/gymbnbschema.PNG]]

## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| firstName | string | not null |
| lastName | string | not null|
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* unique constraint on `username`
* unique constraint on `email`
* Sequelize `hasMany` `Bookings` association
* Sequelize `hasMany` `Reviews` association
* Sequelize `hasOne` `Hosts` association

## `Hosts`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| userId | integer | not null, foreign key |
* `userId` references `Users` Table
* Sequelize `hasMany` `Listings` association
* Sequelize `hasOne` `Users` association

## `Listings`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| address | string | not null |
| cityId | integer | not null, foreign key |
| hostId | integer | not null, foreign key |
| title | string | not null |
| pricePer | numeric | not null, precision: 6, scale: 2 |
| description | text | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `hostId` references `Hosts` table
* `cityId` references `Cities` table
* Sequelize `belongsTo` `Hosts` association
* Sequelize `hasMany` `Reviews` association
* Sequelize `hasMany` `Photos` association
* Sequelize `hasMany` `Bookings` association
* Sequelize `belongsTo` `Cities` association

## `Cities`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| name | string | not null |
| stateId | integer | not null, foreign key |
* `stateId` references `States` table
* Sequelize `hasMany` `Listings` association
* Sequelize `belongsTo` `States` association

## `States`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| name | string | not null
* Sequelize `hasMany` `Cities` association

## `Photos`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id | integer | not null, primary key |
| url | string | not null |
| caption | text | not null | 
| listingId | integer | not null, foreign key |
* `listingId` references `Listings` table
* Sequelize `belongsTo` `Listings` association

## `Bookings`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id | integer | not null, primary key |
| isAvailable | boolean | not null, default true |
| startDate | datetime | not null |
| endDate | datetime | not null |
| listingId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `listingId` references `Listings` table
* `userId` references `Users` table
* Sequelize `belongsTo` `Listings` association
* Sequelize `belongsTo` `Users` association

## `Reviews` 
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id | integer | not null, primary key |
| listingId | text | not null, foreign key |
| userId | integer | not null, foreign key |
| starsRating | integer | not null, min 1, max 5 |
| content | text | |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `listingId` references `Listings` table
* `userId` references `Users` table
* `content` can be null to allow users to add a star-rating without writing a review
* unique index on `[listingId, userId]` 
* Sequelize `belongsTo` `Listings` association
* Sequelize `belongsTo` `Users` association


