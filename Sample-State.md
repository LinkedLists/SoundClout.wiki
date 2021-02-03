```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        userName: "ayayayayayay",
        email: "111@gmail.com"
      },
      2: {
        id: 2,
        userName: "yaayaa",
        email: "222@gmail.com"
      },
      3: {
        id: 3,
        userName: "yeezus",
        email: "333@gmail.com"
      },
    },
    tracks: {
      1: {
        id: 1,
        title: "random jam",
        userId: 4
      },
      2: {
        id: 2,
        title: "i love chinese food",
        userId: 2
      },
    },
  },
    comments: {
      1: {
        id: 1,
        body: "great bop",
        userId: 2,
        trackId: 33,
        commentId: undefined
      },
      2: {
        id: 2,
        body: "what a terrible day to have ears",
        userId: 3,
        trackId: 21,
        commentId: 33
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}