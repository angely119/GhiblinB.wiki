## HTML
* `GET /` Express Static Middleware /public/index.html

## Authentication Routes
* `POST /login` - User Login
* `POST /signup` - User Sign up

## API Routes
### `users`
* `GET /api/users/:id` - Returns user information

### `rentals`
* `GET /api/rentals` - Returns relevant rentals (filtered by `data`/`params`)
* `GET /api/rentals/:id` - Returns a rental 

### `bookings`
* `GET /api/bookings` Returns relevant bookings (filtered by `data`/`params`)
* `GET /api/bookings/:id` - Returns a booking
* `POST /api/rentals/:rental_id/bookings` - Creates a booking for a rental
* `PUT /api/bookings/:id` - Edits a booking
* `DELETE /api/bookings` - Removes a booking

### `reviews`
* `GET /api/reviews` - Returns relevant reviews for a rental (filtered by `data`/`params`)
* `GET /api/reviews/:id` - Returns a review
* `POST /api//rentals/:rental_id/reviews` - Creates a review for a rental
* `PUT /api/reviews/:id` - Edits a review
* `DELETE /api/reviews/:id` - Removes a review 





