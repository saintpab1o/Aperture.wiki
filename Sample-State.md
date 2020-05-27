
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

<br>

      2: {
        id: 5,
        username: "annieleibovitz",
        email: "annieleibovitz@apeture.com",
        photos: [],
        followers_id: [15],      (these people follow me)
        following_id: [1,15],    (I'm following these people)
      },
<br>

      3: {
        id: 15,
        username: "richardavedon",
        email: "richardavedon@aperture.com",
        photos: [23],
        followers_id: [5],       (these people follow me)
        following_id: [1,15],    (I'm following these people)
      }
    },

<br>

    photos: {

      11: {
        id: 23,
        caption: "Aurora"
        location: "Iceland
        photographer_id: 15,
        views: 0
        liker_ids :[5],
        created_at: "5 minuets ago"

    },
<br>

      12: {
        id: 1,
        caption: "Brooklyn Bridge"
        location: "NYC"
        photographer_id: 1,
        views: 100
        liker_ids ;[5,15],
        created_at: "20 days ago"
      },
<br>

      13: {
        id: 2,
        caption: "WTC"
        location: "Financial District"
        photographer_id: 1,
        views: 200
        liker_ids ;[5,15,1],
        created_at: "3 months days ago"
      },
  
<br>


  ui: {
    loading: true/false
  },
<br>
  errors: {
    login: ["Incorrect username or password"],
  },
<br>
  session: { id: 1 }
}

