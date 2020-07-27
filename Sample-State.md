
  ```entities: {
    users: {
      1: {
        id: 1,
        email: "",
        fname: "",
        lname: ""
      }
    },
    spots: {
      1: {
        id: 1,
        userId: 1,
        name: "",
        description: "",
        price: 0,
        amenities: []
        numBeds: 0,
        numBedrooms: 0,
        numBathrooms: 0,
        maxOccupancy: 0,
        numBathrooms: 0.0,
        address: "",
        city: "",
        zipCode: "",
        country: ""
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        spotId: 1,
        body: "",
        rating: 0,
        createdAt: "0000-00-00"
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 1,
        spotId: 1,
        checkIn: 0000-00-00,
        checkOut: 0000-00-00,
        numGuests: 0
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    auth: [],
    rental: [],
    reviews: []
  },
  session: { currentUserId: 25 }
}

