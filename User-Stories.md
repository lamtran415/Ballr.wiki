## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, email, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to my Splash Page.
      * So that I can easily log out to keep my information secure.

## Photo Listing (full CRUD)
### Create Photo

* As a logged-in user, I want to be able to post a new Photo.
  * When I'm on the `/photos` page:
    * I can write and submit a new Photo.

### Viewing Photo

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Photos.
  * When I'm on the `/photos` page:
* As a logged in _or_ logged out user, I want to be able to view a Photo.
  * When I'm on the `/photo/:photoId` page:
    * I can view the content of the Photo

### Updating Photo

* As a logged-in user, I want to be able to edit my Photo by clicking an Edit button.
  * When I'm on the `/photos/:photoId`
    * I can click "Edit" to make permanent changes to a Photo that I have posted.
      * I am able to fix any errors that I've previously made when I created the Photo

### Deleting Photo

* As a logged-in user, I want to be able to delete my Photo by clicking a Delete button associated with the Photo.
  * When I'm on the `/photos/:photoId`
    * I can click "Delete" to permanently delete a Photo I have posted.

## Comments (full CRUD)

### Create Comments
* As a logged-in user, I want to be able to post new comments on a photo.
  * When I'm on the `/photos/:photoId` page:
    * I can write and submit a new comment.
    * URL: `/photos/:photoId/comments`

### View Comments

* As a logged in _or_ logged out user, I want to be able to view a selection of the most comments from a photo.
  * When I'm on the `/photos/:photoId` page:
    * I can view the content of the photo, as well as the associated comments.
    * URL: `/photos/:photoId/comments`


### Updating Comment

* As a logged-in user, I want to be able to edit my comments by clicking an Edit button.
  * When I'm on the `/photos/:photoId` page:
    * I can click "Edit" to make permanent changes to the comments I have posted.
    * URL: `/comments/:commentId` page

### Deleting Comment

* As a logged-in user, I want to be able to delete my comment by clicking a Delete button associated with the Photo.
  * When I'm on the `/photos/:photoId`
    * I can click "Delete" to permanently delete a comment I have posted.

## Albums (full CRUD)

### Create Album

* As a logged-in user, I want to be able to post a new album on user's page.
  * When I'm on the `/photos/users/:userId/albums` page:
    * I can click on the New Album button and create an album while selecting the user's photos to add.

### View Album

* As a logged-in user, I want to be able to view the user's album with photos in it.
  * When I'm on the `/photos/users/:userId/albums/:albumId` page:
    * I can view the content of the album, as well as the associated photos.

### Updating Album

* As a logged-in user, I want to be able to edit my album by clicking the Edit logo button.
  * When I'm on the `/photos/users/:userId/albums/:albumId` page:
    * I can click "Edit" to make permanent changes to the album

### Deleting Album

* As a logged-in user, I want to be able to delete my album by clicking a Delete logo button associated with the Album.
  * When I'm on the `/photos/users/:userId/albums/:albumId`
    * I can click the Delete logo to permanently delete an album I have created.

## Tags (full CRUD)

### Create Tag
* As a logged-in user, I want to be able to create a new tag on my own photos
  * When I'm on the `/photos/:photoId` page:
    * I can click on the tags field and enter a tag I would like to be associated with the photo

### View Tag

* As a logged-in user, I want to be able to view photos with tag
  * When I'm on the `/photos/:photoId` page:
    * I can hover over specific tags and click on it to bring me to the tags page
  * When I'm on the `/photos/tags/:tagId` page:
    * I can view all photos that are associated with the specific tag name

### Deleting Tag

* As a logged-in user, I want to be able to delete my own tags
  * When I'm on the `/photos/:photoId` page:
    * I can hover over the tag and click the "X" button to delete the tag associated with my own photo
