## `HTML`
- `GET /` StatePagesController#root

## API ENDPOINT

### `Users`
- `GET /api/users/:id` (returns users info)
- `POST /api/users` (sign up) 

### `Session`
- `POST /api/session` (login)
- `DELETE /api/session` (logout)

### `Restaurants`
- `GET /api/restaurants` (All Restaurants)
- `GET /api/restaurants/:id` (A Restaurants)
- `POST /api/restaurants/` (Create a Restaurants)
- `PATCH /api/restaurants/:id` (Edit a Restaurants)

### `Reservations`
- `GET /api/users/:id/reservations`
- `POST /api/restaurants/:id/reservations`
- `PATCH /api/reservations/:id`
- `DELETE /api/reservations/:id`


### `Reviews`
- `GET /api/restaurants/:id/reviews`
- `POST /api/restaurants/:id/reviews`
- `PATCH /api/reviews/:id`
- `DELETE /api/reviews/:id`

### `Favorites`
- `GET /api/users/:id/favorites`
- `POST /api/favorites`
- `DELETE /api/favorites/:id`

## `FRONTEND ROUTES`
- `/` (homepage - includes a splash, and indexes restaurants)
- `/login`
- `/signup`
- `/restaurants`
- `/restaurants/:id`
- `/restaurants/reviews`
- `/reviews/:id`
- `/users/:id/reservations`