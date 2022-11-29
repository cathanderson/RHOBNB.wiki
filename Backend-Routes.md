## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - get user's profile
* `POST /api/users` - create new user

### `session`

* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

### `properties`

* `GET /api/properties/` - get all properties
* `GET /api/property/:id` - get one specific property based on id

### `reservations`

* `POST /api/reservations` - create a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - cancel a reservation