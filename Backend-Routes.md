# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `listings`
+ `GET /api/listings` - return listings
+ `GET /api/listings/:id` - return a listing
+ `POST /api/listings` - create a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - remove a listing

### `trips`
+ `GET /api/trips` - return trips
+ `GET /api/trips/:id` - return a trip
+ `PATCH /api/trips/:id` - edit a trip
+ `POST /api/trips` - add a trip
+ `DELETE /api/trips/:id` - delete a trip

### `reviews`
+ `GET /api/reviews` - return reviews
+ `POST /api/reviews` - add a review