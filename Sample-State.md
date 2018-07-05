```js
{
  entities: {
    chirps: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        author_id: 11,
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        author_id: 25
      }
    },
    likes: {
      1: {
        id: 1,
        chirp_id: 2,
        user_id: 11
      },
      2: {
        id: 2,
        chirp_id: 1,
        user_id: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```