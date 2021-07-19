# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | string | not null |
| hashed_password  | binary string | not null |
| email  | string  | not null, indexed, unique  |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `email, unique: true`

# Location
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| location_title  | string | not null |
| images  | array | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `email, unique: true`