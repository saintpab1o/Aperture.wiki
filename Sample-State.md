

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "pm",
        email: "pm@apeture.com",
        photos: [1, 2],
        followers_id: [5,15],  (these people follow me)
        following_id: [],      (I'm following these people)
      },
      2: {
        id: 5,
        username: "annieleibovitz",
        email: "annieleibovitz@apeture.com",
        photos: [9],
        followers_id: [15],      (these people follow me)
        following_id: [1,15],    (I'm following these people)
      },
      3: {
        id: 15,
        username: "richardavedon",
        email: "richardavedon@aperture.com",
        photos: [23],
        followers_id: [5],       (these people follow me)
        following_id: [1,15],    (I'm following these people)
      }
    },
    photos: {
      11: {
        id: 23,
        caption: "Aurora"
        location: "Iceland
        photographer_id: 15,
        views: 0
        liker_ids :[5],

      },
      12: {
        id: 1,
        caption: "Brooklyn Bridge"
        location: "NYC"
        photographer_id: 1,
        views: 100
        liker_ids ;[5,15],
      },
      13: {
        id: 2,
        caption: "WTC"
        location: "Financial District"
        photographer_id: 1,
        views: 200
        liker_ids ;[5,15,1],
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
  },
  session: { id: 1 }
}

