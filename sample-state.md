# Sample State
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "venus",
        email: "venus@example.com",
      },
      2: {
        id: 2,
        username: "saturn",
        email: "saturn@example.com",
      },
    },
    restaurants: {
      1: {
        restaurantId: 1,
        name: "VeryWell Ice Cream",
        address: "14 Union St",
        city: "New York City",
        state: "New York",
        zipCode: 12345,
      },
      2: {
        restaurantId: 2,
        name: "Ample Hills",
        address: "45 Dekalb Ave",
        city: "Brooklyn",
        state: "New York",
        zipCode: 54321,
       },
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
      },
      2: {
        id: 2,
        userId: 2,
        restaurantId: 1,
      },
    },
    reservations: {
      1: {
        reservationId: 1,
        userId: 1,
        restaurantId: 1,
        date: "2023-05-22",
        time: "18:00:00",
        partySize: 4,
      },
      2: {
        reservationId: 2,
        userId: 2,
        restaurantId: 2,
        date: "2023-05-23",
        time: "19:00:00",
        partySize: 2,
      },
    },
  },
  ui: {
    loading: false,
    modal: false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    currentUserId: 2,
  },
}
```