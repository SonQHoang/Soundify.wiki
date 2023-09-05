# Soundify

## Feature 1 - Users [Partial CRUD]

## Sign Up

* As an unregisted and unauthorized user, I want to be able to sign up for Soundify via a sign-up form.

 * When I'm on the ```/signup``` page:
      * I'll be able to enter my username, first name, last name, an optional bio, my email, and set a password
*** Assuming I've inputted all of the information correctly, I'll be able to access the site and start using it sfunctions

      * If I've inputted any information incorrectly, the form will indicate which fields need to be corrected and will still have the information that I had submitted previously

## Log In

* As an registered and unauthorized user, I can access the website via a log-in form
     * When I'm on the ```/login``` page:
           * I'll be able to sign in using my email and password fields on the form provided

           * If I successfully enter my information, I'll be able to access the websites features

           * If I enter the information incorrectly, it will be indicated on the form that one of the fields has an error, which after I correct it, will allow me access to the websites features

## Feature 2 - Playlists [Full CRUD]

** Creating Playlists

* As a logged in user, I want to be able to create my own playlists.
         * When I'm on the ```/playlists/new``` page I will be able to:
                          * Set the name of the playlist

                          * Add a graphic for my playlist

                          * See the total number of songs I have in the playlist

                          * See the details of the songs in my playlist (Name, Author, Length of Song)

                          * Add new songs to the playlist

                          * Delete songs from my playlist
                 * After submitting the information, I will be re-directed to the main page where:
                          * I'll be able to see my playlist and upon pressing its name I will be able to see all of my playlists' details
                          * Once here, I'll be able to update the information if I want by pressing the ```Update Playlist``` button, which will direct me to ```/playlists/update```
                        

## Feature 3 - Albums [Full CRUD]
         * When I'm on the ```/albums/new``` page I will be able to:
                          * Set the name of the playlist
                          * Add a graphic for the album
                          * See the total number of songs I have in the album
                          * See the details of the songs in the album (Name, Author, Length of Song)
                          * Add new songs to the album
                          * Delete songs from my album
         * After submitting the information, I will be re-directed to the main page where I'll be able to see my playlist and upon pressing its name I will be able to see all of my albums' details

         * Once here, I'll be able to update the information if I want by pressing the ```Update Album``` button, which will direct me to ```/albums/update``` where I'll be able to:
                          * Update the information in my album
                          * Delete my album if I desire to
                          


## Feature 4 - Songs [Full CRUD]
* Users should be able to view all Songs.
* Users should be able to add songs to their library.
* Users should be able to update the information on their uploaded songs.
* Users should be able to delete their uploaded songs.

## Feature 5 - Likes [Partial CRUD]
* Users should be able to view the likes on a song.
* Users should be able to like a song.
* Users should be able to unlike a song.
