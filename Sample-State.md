```javascript...
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Cath",
        lastName: "Anderson",
        email: "heyitscath@gmail.com",
      },
      2: {
        id: 2,
        firstName: "Kyle",
        lastName: "Richards",
        email: "iheartmauricio@gmail.com",
        rhFranchise: "rhobh",
      },
    },
    properties: {
      1: {
        id: 1,
        hostId: 2,
        title: "Kyle and Mauricio's Encino Home",
        description: "This house may not belong to the richest girl in Beverly Hills, but it does belong to the luckiest.",
        city: "Encino",
        state: "California",
        price: 500,
        numBeds: 10,
        numBaths: 8,
        lng: -118.49163336580592,
        lat: 34.13683469820869,
        rh_franchise: "rhobh",
      },
      2: {
        id: 2,
        hostId: 2,
        propertyName: "Kyle and Mauricio's Aspen Lodge",
        description: "Steps from the slopes and from the host's favorite hat store, Kemo Sabe.",
        city: "Aspen",
        state: "Colorado",
        price: 510,
        numBeds: 6,
        numBaths: 4,
        lng: -106.82924394518378,
        lat: 39.19189367337145,
        rh_franchise: "rhobh",
      },
    },
    reservations: {
      1: {
        id: 1,
        guestId: 1,
        propertyId: 2,
        checkInDate: 2023-01-07,
        checkOutDate: 2023-02-07,
        numGuests: 2,
      },
    },
    reviews: {
      1: {
        id: 2,
        guestId: 2,
        reviewerName: "Kyle",
        propertyId: 2,
        rating: 5,
        review: "My happy place! So fortunate to be able to visit here with my girlfriends and sister, though it may be a while before we return.",
        reviewDate: "January 2022",
      },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Invalid credentials. Please try another username/password combination."],
  },
  session: {
    currentUserId: 1
  }
}

```