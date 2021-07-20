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
| userId| integer | not null |
 review| text | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |
