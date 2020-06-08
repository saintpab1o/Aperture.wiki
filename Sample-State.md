
  ```
Entities: 

    users: {
      1: {
        id: 1,
        username: "pm",
        email: "pm@apeture.com",
        photos: [1, 2],
        followers_id: [5,15],  (these people follow me)
        following_id: [],      (I'm following these people)
      },


      5: {
        id: 5,
        username: "annieleibovitz",
        email: "annieleibovitz@apeture.com",
        photos: [],
        followers_id: [15],      (these people follow me)
        following_id: [1,15],    (I'm following these people)
      },

      15: {
        id: 15,
        username: "richardavedon",
        email: "richardavedon@aperture.com",
        photos: [23],
        followers_id: [5],       (these people follow me)
        following_id: [1,15],    (I'm following these people)
      }
    },


    photos: {

      23: {
        id: 23,
        caption: "Aurora"
        location: "Iceland
        photographer_id: 15,
        views: 0
        liker_ids :[5],
        created_at: "5 minuets ago"

    },


      1: {
        id: 1,
        caption: "Brooklyn Bridge"
        location: "NYC"
        photographer_id: 1,
        views: 100
        liker_ids ;[5,15],
        created_at: "20 days ago"
      },


      2: {
        id: 2,
        caption: "WTC"
        location: "Financial District"
        photographer_id: 1,
        views: 200
        liker_ids ;[5,15,1],
        created_at: "3 months days ago"
      },
  



  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username or password"],
  },

  session: { id: 1 }
}

