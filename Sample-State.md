```js
{
  entities: {
    books: {
      1: {
        id: 1,
        title: "Hunter X Hunter Vol 1",
        description: "A young man wishes to become a Hunter to find his father, who is also a Hunter",
        author: "Yoshihiro Togashi",
        published_date: "11-13-1998",
        isbn_13: "9781591167532",
        review_ids: [1,45,6,2,8,5]
      }
    },
    users: {
      1: {
        id: 1,
        username: "Mzril",
        bookshelves: ["read", "currently reading", "want to read", "dialogue"]
      },
      2: {
        id: 2,
        username: "Tilda",
        bookshelves: ["read", "currently reading", "want to read", "feel-good"]
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Hunter X Hunter Vol 1 is a great book!"
        value: 4
        comment_ids: [1,8]
      }
    },
    bookshelves: {
      1: {
        id: 1,
        user_id: 1
        title: "read"
        book_ids: [1,10,100,25]
      },
      2: {
        id: 2,
        user_id: 1
        title: "currently reading"
        book_ids: [2,5,7,3]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ReviewForm: ["rating cannot be blank"],
    CommentForm: ["body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```