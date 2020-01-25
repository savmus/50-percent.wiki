## HTML

* GET / StaticPagesController#root

## API Endpoints

### users
* POST /api/users -sign up
* GET /api/users -returns list of users
* GET /api/users/:id -returns specific user
* PATCH /api/users/:id -update user

### session
* POST /api/session -log in
* DELETE /api/session -log out

### photos
* POST /api/users/:id/photos -create new photo
* GET /api/users/:id/photos -returns list of user photos
* GET /api/photos -returns list of all photos
* GET /api/photos/:id -returns specific photo
* PATCH /api/photos/:id -update photo
* DELETE /api/photos/:id -delete photo

### follows
* POST /api/follows -create new follow
* DELETE /api/follows/:id -delete follow

### likes
* POST /api/posts/:id/likes -create new like
* DELETE /api/posts/:id/likes -delete like

### comments
* POST /api/photos/:id/comments -create new comment
* DELETE /api/photos/:id/comments -delete comment