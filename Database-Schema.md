# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | varchar | not null |
| hashed_password  | binary string | not null |
| email  | varchar  | not null, indexed, unique  |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `email, unique: true`

# Location
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| userId  | integer  | not null |
| address  | varchar  | not null |
| name  | varchar | not null |
| price  | decimal  | not null |
| state  | varchar  | not null |
| country | varchar | not null |
| city | varchar | not null |
| lat  | decimal | not null |
| long  | decimal  | not null |
| capacity  | integer  | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

# Bookings
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| locationId | integer  | not null|
| userId  | integer  | not null |
| bookingDate  | datetime | not null  |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |


# Images
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| locationId | integer  | not null|
| url | varchar | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

# Reviews
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| locationId | integer  | not null |
| userId | integer | not null |
| review | text | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |
