### Backend Routes
HTML
* `GET` / StaticPagesController#root
* API Endpoints
### users
* `GET /api/users` - returns the user information of displayed workouts
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## GET /api/users/ :user_id/routes
### routes

* `GET /api/routes` - returns all routes (filtered by data/params)
* `GET /api/routes/:id` - returns route
* `POST /api/routes` - creates a route
* `PATCH /api/routes/:id` - edit a route
* `DELETE /api/routes/:id` - remove a route

### workout

* `GET /api/workouts` - returns all workouts 
* `GET /api/workouts/:id` - returns specific workout
* `POST /api/workouts` - creates a workout
* `PATCH /api/workouts/:id` - edit a workout
* `DELETE /api/workouts/:id` - remove a workout
### comments
* `POST /api/comments` - comment on a route
* `DELETE /api/comments/:id` - delete a comment

* Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See Sample State.