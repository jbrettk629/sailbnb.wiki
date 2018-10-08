Sample State

{
  entities: {
    boats: {
      1: {
        id: 1,
        owner_id: 3,
        marina: "Noank,
        town: "Groton",
        state: "Connecticut",
        rate: 129,
        length: 33,
        brand: "Beneteau",
        sleeps: 3
        moored: false,
        shuttle: false,
        dock_power: true,

        
      },
      4: {
        id: 4,
        owner_id: 3,
        marina: "Noank,
        town: "Groton",
        state: "Connecticut",
        rate: 129,
        length: 33,
        brand: "House Boat",
        sleeps: 5
        moored: false,
        shuttle: false,
        dock_power: true,

      },
      20: {
        id: 20,
        owner_id: 3,
        marina: "Noank,
        town: "Groton",
        state: "Connecticut",
        rate: 129,
        length: 33,
        brand: "Beneteau",
        sleeps: 3
        moored: false,
        shuttle: false,
        dock_power: true,

      }
    },
    users: {
      11: {
        id: 11,
        name: "John Smith",
        email: "js@email.com,
        birthday: 06/29/2001,
        
      },
      25: {
        id: 25,
        name: "Sally Greenwood",
        email: "sg@email.com,
        birthday: 06/29/1989,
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