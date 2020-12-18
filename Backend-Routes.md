# Backend Routes

## HTML

+ `Get /` `StaticPagesController#Root`

## API Endpoints

### `users`
+ `GET /api/user/:id` - returns user information for myList adding and displaying
+ `POST /api/users` - sign up
### `movies`
+ `GET /api/movies` - returns small pieces of data about 20 movies or how many is displayed
+ `GET /api/movies/:id` - returns all data about a specific movie
### `genres`
+ `GET /api/genres` - returns a list of about 20 movies
+ `GET /api/genres/:id` - returns a single genre with a sample list of movies
### `sessions`
+ `CREATE /api/session` - sign in
+ `DELETE /api/session` - sign out
### `myList`
+ `GET /api/mylist/:id` - Displays the users list