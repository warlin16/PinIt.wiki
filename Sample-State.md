```
{
  entities: {
    boards: {
      1: {
        id: 1,
        title: "Fitness Board",
        author_id: 11,
        likes: 12,
      },
      2: {
        id: 2,
        body: "Health food Board",
        author_id: 25,
        likes: 45,
        current_user_likes: true
      },
      3: {
        id: 3,
        body: "Sexy Cars boards",
        author_id: 25,
        likes: 16,
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "Warlin1102",
        img_url: "some_uploaded_image.jpg"
      }
      23: {
        id: 23,
        username: "Batarang",
        img_url: "some_uploaded_image.jpg"
      },
      25: {
        id: 25,
        username: "Batman_22",
        img_url: "some_uploaded_image.jpg"
      }
    }
  },
  pins: {
    25: {
        id: 25,
        user_id: 1
        board_id: 4
        },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    BoardCreate: ["Board title can't be blank"],
  },
  session: {
    id: 57,
    username: "Warlin1102",
    img_url: "some_uploaded_image.jpg"
  }
}
```