# Backend Routes
```
Certainly! Based on your schema, here's a modified version of the backend routes:

HTML:
- GET / - StaticPagesController#FrontendIndex

API Endpoints:
Users:
- GET /api/users - returns the user information of displayed reviews and for the User Search feature
- POST /api/users - user sign up

Session:
- GET /api/session - restore session
- POST /api/session - user log in
- DELETE /api/session - user log out

Reviews:
- GET /api/reviews - returns relevant reviews (filtered by data/params)
- GET /api/reviews/:id - returns a review
- POST /api/reviews - creates a review
- PATCH /api/reviews/:id - edit a review
- DELETE /api/reviews/:id - remove a review

Reservations:
- GET /api/reservations - returns relevant reservations (filtered by data/params)
- GET /api/reservations/:id - returns a reservation
- POST /api/reservations - creates a reservation
- PATCH /api/reservations/:id - edit a reservation
- DELETE /api/reservations/:id - remove a reservation

Please note that the routes are based on the provided schema, and you may need to adjust them based on your specific implementation or requirements.```