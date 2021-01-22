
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
* Sequelize hasMany Posts association
* Sequelize hasOne Feed association

## Posts

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| content | string | not null |
| userId | integer | not null, foreignKey |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* Sequelize belongsTo User association
* Sequelize belongsTo Feed association