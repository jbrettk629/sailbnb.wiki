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
 - GET /api/users/:id/bookings
   - returns all bookings for a current user
 - POST /api/users/:id/bookings/new
   - creates a new booking
 - PATCH /api/users/:id/bookings/:id
   - edits a booking
 - DELETE /api/users/:id/bookings/:id
   - deletes a booking

reviews
 - GET /api/boats/:id/reviews 
   - get all reviews for a boat
 - POST /api/boats/:id/reviews - create a review
 - PATCH /api/reviews/:id - edit a current users review
 - DELETE /api/reviews/:id - remove a current user review