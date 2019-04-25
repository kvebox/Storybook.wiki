```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "vj@gmail.com",
        authoredPostIds: [1, 3],        
      },
      2: {
        id: 2,
        username: "ei@gmail.com",
        authoredPostIds: [2],
      }
    },
    posts: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },
    chirpLikes: {
      1: {
        likerId: 11,
        chirpId: 1,
      },
      1: {
        likerId: 25,
        chirpId: 1,
      },
      3: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```