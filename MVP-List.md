# JoyReads MVP List

JoyReads, a GoodReads clone, is a platform where users can add books to their collection in order to receive recommendations for future readings or share their collections and reviews with other members of the site.

### 1. Hosting on Heroku (07/10/2018)

### 2. New account creation, login, and guest/demo login (07/11/2018, 1.5 days)
  + Users can sign up, sign in, log out
  + Users can use a demo login to try the site
  + Users can't use certain features without logging in (creating bookshelves & reviews)
  + Navbar for signup/login with page styling

### 3. Bookshelves (07/12/2018, 1.5 days)
  + Users start with 3 bookshelves, (read, currently reading, want to read), that are exclusive of each other
  + Users can add other bookshelves that are in-exclusive of their books, and the read status.
  + Users can view all the books that are a part of that selected bookshelf. (Bonus: Select multiple shelves at once)
  + Logged in users can edit the book status in a bookshelf
  + Aside section that is revealed when a user logs in 

### 4. Books (07/13/2018, 1.5 Days)
  + Books have seeds (You wouldn't want any logged in user flooding the DB with fake books)
  + Books can be added to shelves
  + Books have a show page for more detailed info
  + AWS implementation for book covers

### 5. Reviews (07/15/2018, 2 days)
  + Users can CRUD reviews
  + Only a handful of reviews are listed under a book at a time
  + Can be created from the My Books/Bookshelves page or the  
  + Reviews have a link that renders comment creation form (Bonus: Comments)

### 6. Read Status (07/16/2018, 1 day)
  + Books come with a default status of "want to read" when added to a user's books collection.
  + Users can change the read status of books
  + The exclusive read status bookshelves update automatically with the changes in the read status

### 7. (Bonus) Genres/Tags
  + Books can now be tagged according to Genre
  + Certain Genres are mutually exclusive (fiction/nonfiction) and others are not

### 8. (Bonus) Search Books
  + My Books page renders a search bar, where user can search for books by title, description, isbn_13, review score, and genres  
  + Search Results do not include current_user's already categorized books

### 9. Production README (07/19/2018, 0.5 days)