# Routes

## API Endpoints

### `users`
+ `GET /api/users/` - Friends List for current_user
+ `GET /api/users/:user_id` - returns profile info, limited if user != current user.
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `books`
+ `GET /api/books` - returns the current_user's books (You never look at all the books)
+ `GET /api/books/search/:query_string` - returns relevant books (filtered by `data`/`params`) (searchbar)
+ `GET /api/book/:id` - returns a book and its reviews and number of comments on those reviews, as well as status to current user
+ `POST /api/books` - creates a book
+ `PATCH /api/books/:id` - edit a book

### `reviews`
+ `POST /api/books/:book_id/reviews` - create review
+ `DELETE /api/books/:book_id/reviews` - delete review
+ `PATCH /api/books/:book_id/reviews/:id` - edit review

### `shelvings`
+ `POST /api/book/:book_id/shelvings` - create shelving based on :book_id and passed in bookshelf_id
+ `DELETE /api/book/:book_id/shelvings/:id` - delete shelving if user == current_user

### `bookshelves`
+ `GET /api/bookshelves` - obtains all current user's bookshelves
+ `GET /api/bookshelves/:id` - obtains one bookshelf and the associated user and all books
+ `POST /api/bookshelves` - create shelf
+ `PATCH /api/bookshelves/:id` - update shelf
+ `DELETE /api/bookshelves/:id` - delete shelf

### `status`
+ `POST /api/book/:book_id/status/` - create status when you add a book, default - "Not Read"
+ `PATCH /api/book/:book_id/status/:id` - change the read status

---

## Frontend Routes
+ `/`
+ `/login`
+ `/signup`
+ `/books` - shows current_user's books and the books search bar
+ `/users/:userId` - user profile/ limited if current_user != userId
+ `/books/:bookId` - show a book, limited number of reviews and the review form
+ `/bookshelves/:bookshelfId` - shows a bookshelf and the user association
+ `/bookshelves/` - shows all current_user's bookshelves
+ `/books/:query_string` - shows books that the current_user has not yet added that fits queries