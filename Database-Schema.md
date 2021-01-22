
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