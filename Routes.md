## HTML
- GET / StatePagesController#root

## API ENDPOINT

### Users
- GET /api/users/:id
- POST /api/users (sign up) 

### Session
- POST /api/session (login)
- DELETE /api/session (logout)

### Restaurants
- GET /api/restaurants
- GET /api/restaurants/:id
- POST /api/restaurants/
- PATCH /api/restaurants/:id

### Reservations
- GET /api/users/:id/reservations
- POST /api/restaurants/:id/reservations
- PATCH /api/reservations/:id
- DELETE /api/reservations/:id


### Reviews
- GET /api/restaurants/:id/reviews
- POST /api/restaurants/:id/reviews
- PATCH /api/reviews/:id
- DELETE /api/reviews/:id

### Favorites
- GET /api/users/:id/favorites
- POST /api/favorites
- DELETE /api/favorites/:id

## FRONTEND ROUTES
- login
- signup
- restaurants/
- restaurants/:id
- restaurants/reviews
- reviews/:id
- users/:id/reservations