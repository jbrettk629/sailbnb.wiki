
Components are organized as follows:
- `Root`
   - `App` 
      - `Navbar`
      - (main component goes here)
      - `Footer`

 
The following routes, defined in `App`, will render components between `Navbar` and `Footer`

- `/` 
  - `Homepage`

- `/signup` 
   - `SessionForm`


- `/login` 
   - `SessionForm`


- `/boats`
   - `BoatIndex`
       - `BoatIndexItem`

- `/boats/:boatId`
   - `BoatShow`
   - `CreateBooking
   - `Reviews`

- `/bookings` 
   - `BookingsIndex`

