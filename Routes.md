## HTML
- GET / StatePagesController#root

## API ENDPOINT

### users
- GET /api/users/:id
- POST /api/users(sign up) 

### session
- POST /api/session(login)
- DELETE /api/session(logout)

### restaurants
- GET /api/restaurants
- GET /api/restaurants/:id
- POST /api/restaurants/
- PATCH /api/restaurants/:id

###reservations
- GET /api/users/:id/reservations
- POST /api/restaurants/:id/reservations
- PATCH /api/reservations/:id
- DELETE /api/reservations/:id


### reviews
- GET /api/reviews
- GET /api/reviews/:id
- GET /api/restaurants/:id/reviews
- POST /api/restaurants/:id/reviews
- PATCH /api/reviews/:id
- DELETE /api/reviews/:id

###favorites
- GET /api/restaurants/:id/favorites
- POST /api/restaurants/:id/favorites
- DELETE /api/favorites/:id

##FRONTEND ROUTES
- login
- signup
- restaurants/
- restaurants/:id
- restaurants/reviews
- reviews/:id
- users/:id/reservations