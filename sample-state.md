```
{
  entities: {
    channels: {
        1: {
          id: 1,
          title: "App Academy Sep SF",
          user_id: 1
        },
        2: {
          id: 2,
          title: "Fun Facts"
          user_id: 2
        }
    },
    posts: {
      1: {
        id: 1,
        body: "hey programmers",
        authorId: 11,
        channel_id: 1
      },
      2: {
        id: 2,
        body: "Javascript was created in just 10 days",
        authorId: 25,
        channel_id: 2
      },
      3: {
        id: 3,
        body: "cats are cool",
        authorId: 25,
        channel_id: 1
      }
    },
    users: {
      11: {
        id: 11,
        username: "Rick",
        email: "Rick@aa.com"
      },
      25: {
        id: 25,
        username: "John",
        email: "John@aa.com"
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