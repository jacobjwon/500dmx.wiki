## Frontend Routes

* /
* /login
* /signup
* /feed
* /users/:userId
* /photos/new
* /photos/photoId
* /photos/:photoId/edit

## API Endpoints

### Users

* GET /api/users/:id
* POST /api/users
* PATCH /api/users/:id/edit

### Photos

* GET /api/photos
* GET /api/photos/:id
* POST /api/photos
* PATCH /api/photos/:id
* DELETE /api/photos/:id

### Session

* POST /api/session
* DELETE /api/session/:id

### Follows

* POST /api/users/:id/follow
* DELETE /api/users/:id/unfollow