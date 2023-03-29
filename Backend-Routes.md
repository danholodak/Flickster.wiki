key:
* `HTML ACTION /url-path/` - what function it performs
# Backend Routes
## HTML
* `GET /` - return `index.html`
## API Endpoints
### `users`
* `GET /api/users/:userId` - return user profile information
* `POST /api/users/:userId` - edit user information
* `PATCH /api/users` - sign up new user
### `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in existing user
* `DELETE /api/session` - log out current user
### `photos`
* `GET /api/photos/:photoId` - return a single photo
* `GET /api/photos` - return a collection of photos
* `POST /api/photos` - add a photo
* `PATCH /api/photos/:photoId` - edit a photo upload
* `DELETE /api/photos/:photoId` - remove a photo
### `comments`
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:commentId` - edit a comment
* `DELETE /api/comments/:commentId` - remove a comment