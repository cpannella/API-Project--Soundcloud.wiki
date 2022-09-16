Welcome to the API-Project--Soundcloud wiki!


## API Documentation




## Database Schema
![SoundCloud Schema](https://user-images.githubusercontent.com/103207922/190828940-89e20643-c459-4986-af53-05c8cf2054bc.PNG)


## Feature List
Songs - The user will be able to add, delete and edit songs to Sonic cloud. 
Comments - The user will be able to add, remove, or delete their own comments on any song.

## Redux Store Shape

store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      },
      optionalOrderedList: [],
    },
    singleSong: {
      songData,
      Artist: {
        artistData,
      },