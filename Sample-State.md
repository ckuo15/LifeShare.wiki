
````

{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "Eli and I at the beach!",
        image_url: "354.jpg",
        authorId: 11,
        commentId: [3],
        likerId: [12]
      },
      2: {
        id: 2,
        body: "meow",
        image_url: "356.jpg",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "eating healthy", 
        image_url: "23434.jpg",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "dogoo",
        authoredPostIds: [1, 3],
      },
      25: {
        id: 25,
        username: "daisy_123",
        authoredPostIds: [1, 6,8],
      }
    },
  },
  comments: {
    body: "nice!",
    post_id: 4
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
    postForm: ["Caption cannot be blank"],
  },
  session: { currentUserId: 26 }
}

````