# Backend Routes


## HTML:
- `GET /` - StaticPagesController#FrontendIndex

## API Endpoints:

### `users`
- `POST /api/users` - user sign up
- `GET /api/users/:id` - returns the user with specified id
- `PATCH /api/users/:id` - update the user 
- `DELETE /api/users/:id` - deletes the user

### `sessions`
- `GET /api/session` - restore session
- `POST /api/session` - user log in
- `DELETE /api/session` - user log out

### `restaurants`
- `GET /api/restaurants` - returns relevant restaurants (filtered by data/params)
- `GET /api/restaurants/:id` - returns a restaurant
- `POST /api/restaurants` - creates a restaurant
- `PATCH /api/restaurants/:id` - edit a restaurant
- `DELETE /api/restaurants/:id` - remove a restaurant

### `reviews`
- `GET /api/reviews` - returns relevant reviews (filtered by data/params)
- `GET /api/reviews/:id` - returns a review
- `POST /api/reviews` - creates a review
- `PATCH /api/reviews/:id` - edit a review
- `DELETE /api/reviews/:id` - remove a review

### `reservations`
- `GET /api/reservations` - returns relevant reservations (filtered by data/params)
- `GET /api/reservations/:id` - returns a reservation
- `POST /api/reservations` - creates a reservation
- `PATCH /api/reservations/:id` - edit a reservation
- `DELETE /api/reservations/:id` - remove a reservation


