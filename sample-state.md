```
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "hi everyone",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "here are the assignments for today",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "thanks!",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "James",       
      },
      25: {
        id: 25,
        username: "John",
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postform: ["posts body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```