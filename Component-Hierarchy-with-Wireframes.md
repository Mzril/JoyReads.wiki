## Component Hierarchy

* ``Root``
  - ``App``
    - ``NavBar``
    - ``MainPage``
    - ``Footer``

## NavBar
* ``NavBar``
  - Components:
    - ``UserInfoDropdownContainer`` + ``UserInfoDropdown``
    - ``UserButtonsContainer`` +  ``UserButtons``
    - ``BookSearchContainer`` + ``BookSearch``
 
## Books
* ``CurrentUserBooksContainer`` + ``CurrentUserBooks``
  - Route: ``/#/books/`` + ``/#/bookshelves/:id``
    - State: ``books[:id]``, ``bookshelves[:id]``

* ``BookIndexContainer`` + ``BookIndex``
  - Route: ``/#/bookshelves/:id``
    - State: ``bookshelves[:id]``, ``books[:id]``

* ``BookshelvesAsideContainer`` + ``BookshelvesAside``
  - State: ``bookshelves[:id]``

![My Books Layout](https://i.imgur.com/7bgUX6O.png)

* ``BookDetailsContainer`` + ``BookDetails``
  - Route: ``/#/books/:id``  
    - State: ``books[:id]``+``reviews[:id]``

![Book Show Layout](https://i.imgur.com/Pljwt60.png)

## Session
* ``SessionFormContainer`` + ``SessionForm``
  - Route: ``/#/`` 
    - State: ``session[:current_userId]``, ``users[:id]``

![Session](https://i.imgur.com/kkHJJgy.png)

## Footer 

* ``FooterContainer`` + ``Footer``
 
