## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit user information

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `spots`
- `GET /api/spots`- returns relevant spots (filtered by data/params in user search/filters)
- `GET /api/spot/:id` - returns spot and all information associated with that spot

### `reservations`
- `GET /api/reservations`- if there is a reservation then I need to find out how to blank out the calendar dates
- `GET /api/reservation/:id` - returns spot and all information associated with that spot
- `POST /api/reservation` - creates a reservation
- `PATCH /api/reservation/:id` - edit a reservation
- `DELETE /api/reservation/:id` - cancels a reservation

### `reviews`
- `GET /api/reviews`- get reviews and filter by associated spot
- `POST /api/review`- create a review
- `PATCH /api/review/:id` - edits a review
- `DELETE /api/review/:id` - deletes a review
