# API-Routes

Ballr uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Photos (full CRUD)

### Create Photo

* As a logged-in user, I want to be able to post new Photo.
  * `POST /api/photos`

### Viewing Photo

* As a logged-in or logged-out user, I want to be able to view a selection of the most recent Photos.
  * `GET /api/photos`
* As a logged-in or logged-out user, I want to be able to view a Photo.
  * `GET /api/photos/:photoId`

### Updating Photo

* As a logged-in user, I want to be able to edit my Photo by clicking an Edit button.
  * `PUT /api/photos/:photoId`

### Deleting Product

* As a logged-in user, I want to be able to delete my Photo by clicking a Delete button associated with the Photo.
  * `DELETE /api/photos/:photoId`

## Comments/Reviews (full CRUD)

### Create Comments

* As a logged-in user, I want to be able to post new comments on a photo.
  * `POST /api/photos/:photoId/comments`

### View Comments

* As a logged-in or logged-out user, I want to be able to view a selection of the most recent Photos and its associated Comments.
  * `GET /api/photos/:photoId/comments`

### Updating Comment

* As a logged-in user, I want to be able to edit my comments by clicking an Edit button.
  * `PUT /api/comments/:commentId`

### Deleting Comment/Review

* As a logged-in user, I want to be able to delete my comment by clicking a Delete button associated with the Photo.
  * `DELETE /api/comments/:commentId`
