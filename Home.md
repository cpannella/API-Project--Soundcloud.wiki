Welcome to the API-Project--Soundcloud wiki!


## API Documentation




## Database Schema

![Uploading soundcloud_dbdiagram.png…]()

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