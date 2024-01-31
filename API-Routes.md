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
* As a logged-in or logged-out user, I want to be able to view my user photo page.
  * `GET /api/photos/users/:userId`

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

## Albums (full CRUD)

### Create Album

* As a logged-in user, I want to create a new album.
  * `POST /api/photos/users/:userId/albums`

### View Album

* As a logged-in, I want to view my albums
  * `GET /api/photos/users/:userId/albums/:albumId`

### Updating Album

* As a logged-in user, I want to be able to edit my album by clicking an Edit button.
  * `PUT /api/photos/users/:userId/albums/:albumId`

### Deleting Comment/Review

* As a logged-in user, I want to be able to delete my album by clicking a Delete button.
  * `DELETE /api/photos/users/:userId/albums/:albumId`

## Tags (Full CRUD)

### Create Tag

* As a logged-in user, I want to create a new tag.
  * `POST /api/tags`

### View Tag

* As a logged-in user, I want to view all tag photos.
  * `GET /api/tags/:tagId`

### Delete Tag

* As a logged-in, I want to delete my tag by clicking the "X" button.
  * `GET /api/tags/:tagId`

## Search

### View Search

* As a logged-in user, I want to search based on photo titles.
  * `POST /api/search/:query`

## Favorites (Full CRUD)

### Add Favorite

* As a logged-in user, I want to add photo to favorites
  * `POST /api/favorites/users/:userId`

### View Favorites

* As a logged-in user, I want to favorites of a user.
  * `GET /api/favorites/users/:userId`

### Delete Favorite

* As a logged-in, I want to delete a photo from favorites
  * `DELETE /api/favorites/:favoriteId/users/:userId`