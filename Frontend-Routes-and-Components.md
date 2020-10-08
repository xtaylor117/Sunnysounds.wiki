## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/discover`
  + `SongIndex`
    + `SongIndexItem`
+ `/:username`
  + `ProfileComponent`
  + `SongIndex`
    + `SongIndexItem`
+ `/upload`
  + `SongForm`
+ `/:album/:songName`
  + `SongShow`
+ `/:username/tracks`
  + `SongForm`