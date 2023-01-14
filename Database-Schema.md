# Database Schema
![shout_schema](https://user-images.githubusercontent.com/72410777/212441119-d45f0c27-3134-4aff-ad3d-8c429bd4e22d.png)

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name  | string    | not null                  |
| last_name   | string    | not null                  |
| email       | string    | not null, unique          |
| user_name   | string    | not null                  |
| profile_pic | string    |                           |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `businesses`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| owner_id    | integer   | not null, foreign key |
| description | string    | not null              |
| phone_number| string    | not null              |
| business_url| string    | not null              |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| zip_code    | integer   | not null              |
| country     | string    | not null              |
|preview_image| integer   | not null              |
| open        | string    |                       |
| close       | string    |                       |

* `owner_id` references `users` table

## `business_images`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| business_id | integer   | not null, foreign key |
| url         | string    | not null              |

* `business_id` references `businesses` table

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| business_id   | integer   | not null, foreign key |
| review        | string    | not null              |
| stars         | integer   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_id` references `users` table
* `business_id` references `businesses` table

## `review_images`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| review_id   | integer   | not null, foreign key |
| url         | string    | not null              |

* `review_id` references `reviews` table


## `types`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| type        | string    | not null              |

## `amenities`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

## `Join Tables`

### `favorites`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| user_id     | integer   | not null, foreign key |
| business_id | string    | not null, foreign key |

* `user_id` references `users` table
* `business_id` references `businesses` table

### `business_amenities`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| amenities_id| integer   | not null, foreign key |
| business_id | string    | not null, foreign key |

* `business_id` references `businesses` table
* `amenities_id` references `amenities` table

### `business_types`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| type_id     | integer   | not null, foreign key |
| business_id | string    | not null, foreign key |

* `type_id` references `type` table
* `business_id` references `businesses` table

### `useful_reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| user_id     | integer   | not null, foreign key |
| review_id   | string    | not null, foreign key |

* `user_id` references `users` table
* `review_id` references `reviews` table

### `cool_reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| user_id     | integer   | not null, foreign key |
| review_id   | string    | not null, foreign key |

* `user_id` references `users` table
* `review_id` references `reviews` table

### `funny_reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| user_id     | integer   | not null, foreign key |
| review_id   | string    | not null, foreign key |

* `user_id` references `users` table
* `review_id` references `reviews` table

