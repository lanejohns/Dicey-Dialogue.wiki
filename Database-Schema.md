
## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* unique index on email
* Sequelize hasMany Tales association
* Sequelize hasOne Lore association
* Sequelize hasMany liked_tales association

## Tales

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| content | string | not null |
| userId | integer | not null, foreignKey |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Sequelize belongsTo User association
* Sequelize belongsTo Lore association

## Lore

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| userId | integer | not null, foreignKey |
| postId | integer | not null, foreignKey |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Lore is a joins table between users and tales
* Sequelize Lore belongs to User association

## liked_tales

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| userId | integer | not null, foreignKey |
| postId | integer | not null, foreignKey |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Sequelize belongsTo User association


