
## `users`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`name` | string | not null
`email` | string | not null, indexed, unique
`birthday` | date | not null
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not  null
`updated_at` | datetime | not null

 - index on `email, unique: true`
 - index on `session_token, unique: true`
 - `user` has_many `boats`
 - `user` has_many `bookings`
 - `user` has_many `reviews`

## `boats`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`owner_id` | string | not null, foreign key
`description` | text |
`marina` | string | 
`town` | string | not null
`state` | string | not null
`rate` | integer | not null
`length` | integer | not  null
`brand` | string | 
`sleeps` | string | not null
`moored` | boolean | not  null
`shuttle` | boolean | not null
`dock_power` | boolean | not null
`created_at` | datetime | not  null
`updated_at` | datetime | not null
 - `owner_id` references `users`
 - index on `user_id`
 - `boat` belongs_to `owner`
 - `boat` has_many `reviews`

## `bookings`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`checkin` | date | not null
`checkout` | date | not null
`status` | string | not null
`boat_id` | integer | not null, foreign key
`user_id` | integer | not null, foreign key
`created_at` | datetime | not  null
`updated_at` | datetime | not null

 - `boat_id` references `boats`
 - `user_id` references `users`
 - `bookings belong_to user`
 - `bookings belong_to boat`
 - index on `user_id`
 - index on `boat_id`

## `reviews`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`boat_id` | integer | not null, foreign key
`comment` | text | not null
`rating` | integer | not null
`created_at` | datetime | not  null
`updated_at` | datetime | not null

 - `user_id` references `users`
 - `boat_id` references `boats`
 - `review belongs_to user`
 - `review belongs_to boats`
 - index on `user_id` 
 - index on `boat_id`