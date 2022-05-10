# Backend Routes

## HTML
+ `GET /` - `StaticPagesController#root`

## API Endpoints 

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` -show user
+ `PATCH /api/users/:id` -update user information
+ `DELETE /api/users/:id` -delete user account

### `session`
+ `POST /api/session` - sign user in  
+ `DELETE /api/session` - sign user out

### `events`
+ `GET /api/events` - returns all events
+ `GET /api/events/:id` - displays specific event
+ `POST /api/events` - creates new event
+ `PATCH /api/events/:id` - update an event
+ `DELETE /api/events/:id` - remove an event

### `registration`
+ `GET /api/users/:user_id/registrations` - display registered events for current user  
+ `POST /api/events/:event_id/registrations` - register for event  
+ `DELETE /api/registration/:id` - delete registration  

### `bookmarks`
+ `GET /api/users/:id/bookmarks` - display bookmarked events for current user
+ `POST /api/events/:event_id/bookmarks` - bookmark an event  
+ `DELETE /api/bookmarks/:id` - delete a bookmarked event  




