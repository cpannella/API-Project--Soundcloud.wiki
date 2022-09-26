Welcome to the API-Project--Soundcloud wiki!


## API Documentation

[Checkout the backend docs here](https://github.com/cpannella/API-Project--Soundcloud/blob/main/backend/README.md)


## Database Schema
<img width="603" alt="soundcloud_dbdiagram" src="https://user-images.githubusercontent.com/103207922/190829182-ef669ca1-f193-4dc1-974e-4b5ae0522051.png">


## Feature List
Songs - The user will be able to add, delete and edit songs to Sonic cloud. 
Comments - The user will be able to add, remove, or delete their own comments on any song.


## Redux Store Shape
```
SONGS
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
 comments: {
      commentData
    }
}
```