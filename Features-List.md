# Soundify

## Feature 1 - Albums [Full CRUD]

### Creating Albums

* As a logged in user, I want to be able to create my own albums.
    * When I'm on the ```/albums/new``` page I will be able to:

           * Set the name of the playlist

           * Add a graphic for the album

           * Set the total number of songs I have in the album

           * Set the details of the songs in the album (Name, Author, Length of Song)

           * Add new songs to the album

           * Delete songs from my album

    * After submitting the information, I will be re-directed to the main page where I'll be able to see all of my albums and upon pressing the name of the album I created, I will be able to see all of that albums' details

### Reading Albums

* As a logged in user, I want to be able to see the album that I've created.
    * When I'm on the ```/albums/<int:albums``` page I will be able to:

           * See the name of the playlist

           * See the graphic for the album

           * See the total number of songs I have in the album along with their details (Name, Author, Length of Song)

### Updating Albums

* As a logged in user, I want to be able to update my own albums.
    * When I'm on the ```/albums/update``` page I will be able to:

           * Change the name of the playlist

           * Change the graphic for the album

           * Add new songs to the playlist, which should be reflected in the total number of songs I have in the album

    * After submitting the changes, I will be re-directed to the main page where I'll be able to see my albums and upon pressing the name of the album that I updated I will be able to see all of that albums' details

### Deleting Albums

* As a logged in user, I want to be able to delete my own albums.
    * When I'm on the ```/albums/update``` page I will have the option to:

           * Delete songs from my album, which should result in the song in question being removed from the song list and the total number of songs decreasing

           * Delete the entire album if I should choose so, which will direct me back to the ```/albums``` page where I'll be able to see the changes that I made.

    * After submitting these changes, I will be rediected to the ```/albums``` page where I'll be able to see the changes that I made.


## Feature 2 - Playlists [Full CRUD]

### Creating Playlists

* As a logged in user, I want to be able to create my own playlists.
    * When I'm on the ```/playlists/new``` page I will be able to:
           * Set the name of the playlist

           * Add a graphic for my playlist

           * See the total number of songs I have in the playlist

           * See the details of the songs in my playlist (Name, Author, Length of Song)

           * Add new songs to the playlist

           * After submitting the information, I will be re-directed to the main page where I'll be able to see my playlist and upon pressing its name I will be able to see all of my playlists' details.

### Reading Playlists

       * See the name of the playlist

       * See the graphic for the playlist

       * See the total number of songs I have in the playlist along with their details (Name, Author, Length of Song)

       * Be able to see the playlist as well on the sidebar of ```/```

* As a logged in user, I want to be able to update any of my playlists.
    * When I'm on the ```/playlists/update``` page I will be able to:

           * Update the information in my playlist such as updating the playlist graphic or updating the name of the playlist

           * Add songs to the playlist which should adjust the total song count of the playlist

    * After submitting the changes, I will be re-directed to the main page where I'll be able to see my playlist and upon pressing its name I will be able to see all of my updated details of my playlist

* As a logged in user, I want to be able to delete any of my playlists.
    * When I'm on the ```/playlists/update``` page I will be able to:

           * Delete songs from the playlist which should adjust the total song count of the playlist

           * Delete the entire playlist if I should choose so.

After submitting the changes, I will be redirected back to the ```/playlists``` page where I'll be able to see that the playlist is question deleted / has been adjusted.

## Feature 3 - User Profiles [Partial CRUD]

### Sign Up

* As an unregisted and unauthorized user, I want to be able to sign up for Soundify via a sign-up form.

 * When I'm on the ```/signup``` page:
      * I'll be able to enter my username, first name, last name, an optional bio, my email, and set a password
*** Assuming I've inputted all of the information correctly, I'll be able to access the site and start using it sfunctions

      * If I've inputted any information incorrectly, the form will indicate which fields need to be corrected and will still have the information that I had submitted previously

### Log In

* As an registered and unauthorized user, I can access the website via a log-in form
     * When I'm on the ```/login``` page:
           * I'll be able to sign in using my email and password fields on the form provided

           * If I successfully enter my information, I'll be able to access the websites features

           * If I enter the information incorrectly, it will be indicated on the form that one of the fields has an error, which after I correct it, will allow me access to the websites features
                          
## Feature 4 - Songs [Full CRUD]
* Users should be able to view all Songs.
* Users should be able to add songs to their library.
* Users should be able to update the information on their uploaded songs.
* Users should be able to delete their uploaded songs.

## Feature 5 - Likes [Partial CRUD]
* Users should be able to view the likes on a song.
* Users should be able to like a song.
* Users should be able to unlike a song.

## Bonus Feature 6 : Crossfade [Full CRUD]
* Users can create create custom crossfade profiles, specifying different crossfade durations for different song types e.g.: shorter crossfades for upbeaet playlists, longer crossfades for more mellow playlists 
* Users can read their current crossfade settings and view a list of available crossfade profiles and their descriptions
* Users can update their cross fade settings by changing the crossfade duration
* Users can also modify their custom crossfade profiles, adjusting duration or description
* Users can delete their curstom crossfade profiles
* Users can deacticate crossfade entirely by setting duration to zero
