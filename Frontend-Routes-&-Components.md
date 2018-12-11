# Frontend Routes and Components

## Main Components/Hierarchy:
- `Root`
    - `App`
        - `NavBar`
        - `MainPage`
        - `AudioPlayer`
## Home
- `/`
    - `SongIndex`

## Login/Sign Up
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`
## Home
- `/stream`
    - `SongIndex`
        - `SongIndexItem`
- `/:username`
    - `ProfileIndex`
        - `SongIndexItem`
- `/songs/:id`
    - `SongShow`
    - `SongIndexItem`
    - `CommentsFrom`
    - `CommentsContainer`
- `/upload`
    - `SongForm`

## Summary

- `/login`
- `/signup`
- `/upload` (Track Create Page)
- `/stream` (User Home Landing Page)
- `/:username` (User Home Page)
- `/songs/:id` (Track Show Page)