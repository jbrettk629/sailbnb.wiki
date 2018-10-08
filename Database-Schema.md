Schema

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

## `boats`
column name | data type | details
-|-|-
`id` | integer | not null, primary key
`owner_id` | string | not null, foreign key
`marina` | string | not null
`town` | string | not null
`state` | string | not null
`rate` | integer | not null
`length` | integer | not  null
`brand` | string | not null
`sleeps` | string | not null
`moored` | boolean | not  null
`shuttle` | boolean | not null
`dock_power` | boolean | not null
`created_at` | datetime | not  null
`updated_at` | datetime | not null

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