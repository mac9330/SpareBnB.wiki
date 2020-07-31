# Schema

## Users
|Column Name|Data type|Details
|---------------|-------|-------|
|id             |integer|not null, primary key
|email          |string |not null, indexed, unique
|fname          |string |not null
|lname          |string |not null
|password_digest|string |not null
|session_token  |string |not null, indexed, unique
|created_at     |string |not null
|updated_at     |string |not null

* index on `email` and `session_token unique: true`
* a `user` can have many `spots`
* a `user` can have many `bookings`

## Spots
|Column Name  |Data type|Details
|-------------|---------|-------
|id           | integer | not null, primary key 
|user_id      | integer | not null, foreign key 
|name         | string  | not null
|description  | text    | not null
|price        | float   | not null
|num_beds     | integer | not null
|num_bedrooms | integer | not null
|num_bathrooms| float   | not null
|max_occupancy| integer | not null
|address      | string  | not null
|city         | string  | not null
|zip code     | integer | not null
|country      | string  | not null
|created at   | string  | not null
|updated at   | string  | not null

* index  on `user_id`, `city`, `zip_code`, `country`
* a `spot` can have many bookings
* a `spot` belongs to a `user` (owner)
* a `Spot` can have many `Spot_Amenities`
* a `Spot` can have many `Amenities` through `Spot_Amenities`

## Reviews
|Column Name| Data Type | Details
|-----------|-----------|--------
|id         | integer   | not null, primary key
|user_id    | integer   | not null
|spot_id    | integer   | not null
|rating     | integer   | not null
|description| text      | 
|created at | string    | not null
|updated at | string    | not null

* index on `user_id` and `spot_id` 
* a `review` belongs to a `spot` and a `user`

## Reservations
|Column Name| Data Type | Details
|-----------|-----------|--------
|id         | integer   | not null, primary key
|user_id    | integer   | not null
|spot_id    | integer   | not null
|check_in   | datetime  | not null
|check_out  | datetime  | not null
|num_guests | integer   | not null
|created at | string    | not null
|updated at | string    | not null

## Spot_Amenities
|Column Name| Data Type | Details
|-----------|-----------|--------
|id         | integer   | not null, primary key
|amenity_id | integer   | not null
|spot_id    | integer   | not null
|created at | string    | not null
|updated at | string    | not null

* index on `amenity_id` and `spot_id`
* a `Spot_Amenities` belongs to a `amenity` 
* a `Spot_Amenities` belongs to a `spot`
* `Spot_Amenties` is a many to many joins table between `amenities` and `spots`

## Amenities
|Column Name| Data Type | Details
|-----------|-----------|--------
|id         | integer   | not null, primary key
|name       | string    | not null
|icon       | image     | not null
|created at | string    | not null
|updated at | string    | not null

* an `Amenity` can have many `Spot_Amenities`
* an `Amenity` can have many `Spots` through `Spot_Amenities`







