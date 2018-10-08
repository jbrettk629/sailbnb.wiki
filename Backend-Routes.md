Backend Routes

HTML
 - GET / StaticPagesController#root

API EndPoints

users
 - GET /api/users/user_id
    - returns the user information
 - Post /api/users 
    - sign up

session
 - POST /api/session
    - login
 - DELETE /api/session
    - log out

boats
 - GET /api/boats
   - returns relevant boats (filtered by data/params)
 - GET /api/boats/:id
   - returns information for a boat
 
bookings
 - GET /api/users/:user_id/bookings
   - returns all bookings for a current user
 - POST /api/users/:user_id/bookings/new
   - creates a new booking
 - PATCH /api/users/:user_id/bookings/:booking_id
   - edits a booking
 - DELETE /api/users/:user_id/bookings/:booking_id
   - deletes a booking

reviews
 - GET /api/boats/:id/reviews 
   - get all reviews for a boat
 - POST /api/boats/:boat_id/reviews 
   - create a review
 - PATCH /api/boats/:boat_id/reviews/:rev_id 
   - edit a current users review
 - DELETE /api/boats/:boat_id/reviews/:rev_id 
   - remove a current user review