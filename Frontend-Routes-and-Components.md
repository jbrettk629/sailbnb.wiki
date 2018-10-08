FE Routes & Components

Components are organized as follows:
- Root
   - App 
      - Navbar
      - Boats
      - Boat Page
      - Bookings
      - Footer

 
The following routes, defined in App, will render components between Navbar and Footer

/ - homepage

/signup - popup to sign up
   - SessionForm


/login - popup to login
   - SessionForm


/boats - page showing all rentals after a search
   - Boat Index
       - Boat Index Item

/boats/:boatId - single show page for rental
   - Boat Show Page
   - Reviews after boat info

/bookings/new
   - New Booking page

/bookings - page that shows the current users bookings (past & present)
   - BookingsIndex

