# User Stories

## Homepage

* As an unregistered and unauthorized user when I navigate to the homepage I see a selection of albums with prompts to show all.
* I will also see two buttons at the top to log in and sign up.
* A sidebar will also be displayed with options to take me home, create playlists, and a search feature.

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* While logged out the home page features a log in button and a sign up button with some artists and albums displayed.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form and redirect to the home page.
    * Upon login the home page removes the log in and sign up button and replaces with a user button and also shows a section of my playlists and shows my playlists in the sidebar.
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

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Albums
 
***

### Show all albums

* When I click on the show all albums button or albums title on the home page I am redirected to '/albums'. The albums here show the albums image, title, and artist name. Here I see a list of all the albums that I can click to get redirected to the albums details '/albums/:id'.

### Show album details

* When I am on an albums details page I can see the albums cover art, title, artist name, monthly listens, and a list of all the albums tracks. I can also see a play button to start the album from the first song or be able to click on each individual song to listen to. Each song listed in the album has the songs name, the artist name under the title as well as the length of the song. I can also see a like button to see if I have the song liked or can like the song. 
* When logged out if I try to click on any songs to listen to I am redirected and prompted to log in.
* If I am the owner of the current album I see buttons to delete the album, update the album, and add songs to the album.

### Create an album

* When logged in the sidebar will feature a create an album button. When clicked it will bring up a modal to create an album. 
* This form will require the name of the album, the cover art, release date, and name of artist.
* Validation errors will show if any of the info inputted is invalid.
* Upon succesful creation of an album you are redirected to '/albums/:id' for the album you just created.

### Update an album

* When I click on the button to update an album it brings up a modal of the info of the album with the fields populated with the current albums info.
* Validation errors will show if any of the info inputted is invalid.
* Upon succesful update of an album you are redirected to '/albums/:id' for the album you just updated.

### Delete an album

* When I click on the button to delete an album a modal displays with a confirmation to ensure you want to delete the album.
* If the button is clicked to not delete the album the modal closes.
* If the delete an album button is clicked the album is deleted and you are redirected to the home page.

## Songs

### View songs

* Songs can be viewed and played when on an album's or playlist's page.
* Songs can be played, paused, skipped, and started from beginning. There is also a bar that displays where you can scroll through the songs length. A timer is displayed to show the current time the song has played as well as how much time is left.
* The songs name, artist name, length of song, and a button to like the song. You can also see a menu to add the song to a playlist. If you are logged in and owner of album or playlist we can delete or update the song in this menu.

### Create songs

* When on the albums page as the owner of the album we can see a button to add a song to the album.
* This will open a modal with a form to input the songs name, track number, time?, and audio file. 
* Validation errors will show if any of the info inputted is invalid.
* Upon succesful creation of the song modal will close and show the song in the album.

### Update songs

* When on the albums page as the owner of the album we can see a button to update a song to the album.
* This will open a modal with a form to update the song info with the fields filled with current info.  
* Validation errors will show if any of the info inputted is invalid.
* Upon succesful update of the song modal will close and show the updated song in the album.

### Delete song

* When on the albums page as the owner of the album we can see a button to delete a song to the album.
* This will open a modal with a confirmation to delete the song.
* If the button to not delete is clicked it closes the modal.
* If the delete button is clicked the song is removed and the song is shown to be removed from the album and all playlists as its removed from database.

## Playlists  

### Get all playlists

* As a logged in user all of your current playlists will be displayed on the sidebar to the left. 
* The only info displayed is the name of playlist and playlist image.
* When clicked you are redirected to 'playlist/:id'

### Get playlist by id

* When I am on an playlists details page I can see the playlists cover art, title, and a list of all the playlists tracks. I can also see a play button to start the playlist from the first song or be able to click on each individual song to listen to. Each song listed in the playlist has the songs name, the artist name under the title as well as the length of the song. I can also see a like button to see if I have the song liked or can like the song.
* A menu is displayed to delete or update your playlist. On each song you also have the option to remove song from playlist. Like buttons can also be seen to like or unlike song.

### Create playlist

* When I click the create playlist button a modal opens to create a playlist title and add an optional image.
* Validation errors will show if any of the info inputted is invalid.
* Upon succesful creation of playlist the playlist will be shown on the left sidebar.

### Delete playlist

* On the details page when pressing the delete playlist button a modal opens to confirm deletion.
* If the button to not delete is clicked it closes the modal.
* If the delete button is clicked the playlist is removed from the site and you are redirected to home. 

## Likes

### Get liked songs in side bar

* All liked songs are viewed in the playlist named Liked Songs in the bar on the left.
* If the playlist is clicked you are redirected to '/liked_songs'

### Get liked songs details

* When I am on the liked songs details page I can see the playlists cover art, title, number of songs, and a list of all the playlists tracks. I can also see a play button to start the playlist from the first song or be able to click on each individual song to listen to. Each song listed in the playlist has the songs name, the artist name under the title as well as the length of the song. I can also see a like button to see if I have the song liked or can like the song.

### Liking a song

* If a song is liked it populates your liked songs playlist with the song.
* This playlist is created when the first song is liked.

### Unliking a song

* If I unlike a song the song is removed from the playlist.
* If all songs are unliked on the page a message is shown telling the user that this is where the liked songs will appear.
* This playlist is deleted when there is no liked songs.