# Backend Route
## HTML
* `GET /` - return `index.html`
## API Endpoints
### `users`
* `GET /api/users/:id` - return user profile information
* `PATCH /api/users/:id` - edit user information
* `POST /api/users` - sign up new user
### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in existing user
* `DELETE /api/session` - log out current user
### `photos`
* `GET /api/photos/:id` - return a single photo
* `GET /api/photos` - return a collection of photos
* `POST /api/photos` - add a photo
* `PATCH /api/photos/:id` - edit a photo upload
* `DELETE /api/photos/:id` - remove a photo
### `comments`
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment