## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - create new user

### `session`

* `POST /api/session` - log in user
* `DELETE /api/session` - log out user
* `GET /api/session` - get current session user

### `properties`

* `GET /api/properties/` - get all properties
* `GET /api/properties/:id` - get one specific property based on id

### `reservations`

* `GET /api/reservations` - show all reservations for current user
* `GET /api/reservations/:id` - show individual reservation for current user
* `POST /api/reservations` - create a reservation
* `PATCH /api/reservations/:id` - modify a reservation
* `DELETE /api/reservations/:id` - cancel a reservation