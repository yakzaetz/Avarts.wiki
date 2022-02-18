`Users`

- `GET, /api/users` - list of users
- `GET, /api/users/:id` - user's dashboard
- `POST, /api/users` - sign up
- `PUT, /api/users/:id` - edit user's information


`Activities `

- `GET, /api/activities` - list all activities
- `GET, /api/activities/:id` - list a specific activity
- `POST, /api/activities` - create an activity
- `PUT, /api/activities/:id` - edit an activity
- `DELETE, /api/activities/:id` - delete a specific activity
- `GET, /api/users/:id/activities` - list the activities of a specific user

`Routes` 

- `GET, /api/users/:id/routes` - gets the routes that a specific user created
- `GET, /api/routes/:id` - gets all routes
- `POST, /api/routes` - creates a route
- `PUT, /api/routes/:id` - edits a specific route
- `DELETE, /api/routes/:id` - deletes a specific route

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
