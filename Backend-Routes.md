# Backend Routes
## HTML
* `GET / StaticPagesController#root`

***

## API Endpoints

### users
* `GET /api/users/:id - user profile`
* `POST /api/users - sign up`

***

### session
* `POST /api/session - log in`
* `DELETE /api/session - log out`

***

### spots
* `GET /api/spot` - return a list of spots
* `GET /api/spot/:id` - return a spot
* `POST /api/spot/` - create a spot
* `PATCH /api/spot/:id` - edit a spot
* `DELETE /api/spot/:id` - delete a spot

***

### reviews
* `POST /api/spot/:id/review` - review a spot
* `DELETE /api/spot/:id/review` - delete a review
* `GET /api/spot/:id/reviews` - get all reviews for a spot
* `PATCH /api/spot/:id/review` - edit a review

***

### reservations
* `GET /api/users/:id/reservations` - return a users reservations
* `GET /api/spot/:id/reservations` - return a spots reservations
* `POST /api/spots/:id/reservations` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - delete a reservation





