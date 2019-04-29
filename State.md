```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "vj@gmail.com",
        first_name: "Victoria",
        last_name: "J",
        birthday: "1/1/11",
        gender: "F",
        authoredPostIds: [1, 3],
        createdAlbumsId: 1,        
      },
      2: {
        id: 2,
        username: "ei@gmail.com",
        first_name: "Emory",
        last_name: "I",
        birthday: "2/2/22",
        gender: "M",
        bio: "bird"
        authoredPostIds: [2],
        likedPostIds: [1,3]
      }
    },
    posts: {
      1: {
        id: 1,
        body: "hello world",
        authorId: 1,
      },
      2: {
        id: 2,
        body: "good morning",
        authorId: 2,
      },
      3: {
        id: 3,
        body: "farewell child",
        authorId: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        body: "oh no",
        commenterId: 1,
        postId: 2,
      }
    },
    likes: {
      1: {
        likerId: 1,
        postId: 2,
      },
      2: {
        likerId: 2,
        commentId: 1,
      },
      3: {
        likerId: 2,
        postId: 3,
      },
    },
    albums: {
      1: {
        authorId: 1,
        containedPhotosId: [1,2]
      },
    },
    photos: {
      1: {
        albumId: 1,
        photoUrl: "vhjoh.com/1.png",
      },
      2: {
        albumId: 2,
        photoUrl: "vhjoh.com/2.png",
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    birthday: ["is not a valid birthday"],
    signup: ["{ } is required"],
    postForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```