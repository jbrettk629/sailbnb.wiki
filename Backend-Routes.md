Backend Routes

**HTML**

***

 - `GET` / `StaticPagesController#root`

**API EndPoints**

***

**`users`**
 - `GET /api/users/user_id`
    - returns the user information
 - `Post /api/users` 
    - sign up

**`session`**
 - `POST /api/session`
    - login
 - `DELETE /api/session`
    - log out

**`boats`**
 - `GET /api/boats`
   - returns relevant boats (filtered by data/params)
 - `GET /api/boats/:id`
   - returns boat show page
 
**`bookings`**
 - `GET /api/bookings/:type/:id`
   - returns all bookings for a boat or user
 - `POST /api/bookings`
   - creates a new booking
 - `DELETE /api/bookings/:booking_id`
   - deletes a booking

**`reviews`**
 - `GET /api/boats/:boat_id/reviews`
   - get all reviews for a boat
 - `POST /api/boats/:boat_id/reviews` 
   - create a review
 - `PATCH /api/boats/:boat_id/reviews/:rev_id`
   - edit a current users review
 - `DELETE /api/boats/:boat_id/reviews/:rev_id` 
   - remove a current user review
```