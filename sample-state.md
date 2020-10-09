```js

{
  entities: {
    artists: {
      1: {
        id: 1,
        username: "tlee",
        email: musicuriosity@gmail.com,
      },
      2: {
        id: 2,
        username: "QUEEN",
        email: queen@aa.io,
      },
      3: {
        id: 3,
        username: "sennacythegreat",
        email: sennacy@aa.io,
      }
    },
    albums: {
      11: {
        id: 11,
        title: "A Night At The Opera",
        artistId: 2, 
      },
      25: {
        id: 25,
        title: "I AM SENNACY",
        artistId: 3,
      }
    },
    songs: {
      14: {
        id: 14,
        title: "Bohemian Rhapsody",
        songableId: 11,
        audioUrl: ''
      },
      17: {
        id: 17,
        title: "Homage to Sennacy",
        songableId: 3,
        audioUrl: ''
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}