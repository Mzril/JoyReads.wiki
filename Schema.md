# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, unique          |
| `profile_url`     | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `books`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `author`             | string    | not null                       |
| `isbn_13`            | string    | not null, indexed, unique      |
| `published_date`     | date      | not null,                      |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `isbn_13`

## `bookshelves`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `user_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `[:user_id]`
+ index on `[:title, :user_id], unique: true`

## `shelvings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `bookshelf_id`       | integer   | not null, indexed, foreign key |
| `book_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `[:user_id]`
+ index on `[:book_id]`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `book_id`         | integer   | not null, indexed, foreign key |
| `rating`          | integer   | not null                       | 
| `body`            | text      |                                |   
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `book_id` references `books`
+ index on `[:book_id, :user_id], unique: true`

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `review_id`       | integer   | not null, indexed, foreign key |
| `body`            | text      |                                |   
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `review_id` references `books`

## `status`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `book_id`         | integer   | not null, indexed, foreign key |
| `current_status`  | string    | not null, default: "Not Read"  |   
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `book_id` references `books`
+ index on `[:book_id, :user_id], unique: true`
+ `current_status` `inclusion: {in: [read, currently reading, want to read]}`