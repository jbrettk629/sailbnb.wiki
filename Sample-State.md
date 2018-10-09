

```js
{
  entities: {
    boats: {
      1: {
        id: 1,
        owner_id: 3,
        marina: "Noank",
        town: "Groton",
        state: "Connecticut",
        country: "USA",
        rate: 129,
        length: 33,
        brand: "Beneteau",
        sleeps: 3
        moored: true,
        shuttle: true,
        dock_power: false,
      },
      4: {
        id: 4,
        owner_id: 12,
        marina: "",
        town: "Naples",
        state: "",
        country: "Italy"
        rate: 500,
        length: 78,
        brand: "Prestige Yachts",
        sleeps: 8
        moored: false,
        shuttle: false,
        dock_power: true,
      },
      20: {
        id: 20,
        owner_id: 7,
        marina: "",
        town: "Paris",
        state: "",
        country: "France",
        rate: 129,
        length: 33,
        brand: "House boat",
        sleeps: 4
        moored: false,
        shuttle: false,
        dock_power: true,
      }
    },
    users: {
      11: {
        id: 11,
        name: "John Smith",
        email: "js@email.com",
        birthday: 06/29/2001,
        
      },
      25: {
        id: 25,
        name: "Sally Greenwood",
        email: "sg@email.com",
        birthday: 06/29/1989,
      }
    }
    bookings: {
      1: {
        checkin: 10/12/2018,
        checkout: 10/15/2018,
        boat_id: 4,
        user_id: 15
      }
      6: {
        checkin: 1/13/2018,
        checkout: 1/15/2018,
        boat_id: 20,
        user_id: 3
      }
    }
    reviews: {
      2: {
        user_id: 3,
        boat_id: 6,
        comment: "Dave and his boat were awesome!"
        rating: 4.5
      }
      7: {
        user_id: 8,
        boat_id: 20,
        comment: "Toilet made the whole boat stink, booked 
                  for 3 days, left after one. Avoid!!"
        rating: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```