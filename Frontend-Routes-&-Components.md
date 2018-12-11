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
        - `SongIndexItem`

## Login/Sign Up
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`

## User Page
- `/:username`
    - `ProfileIndex`
        - `SongIndexItem`

## Song Page
- `/songs/:id`
    - `SongShow`
    - `SongIndexItem`
    - `CommentsFrom`
    - `CommentsContainer`

## Song Upload Page
- `/upload`
    - `SongForm`

## Summary

- `/login`
- `/signup`
- `/upload` (Track Create Page)
- `/stream` (User Home Landing Page)
- `/:username` (User Home Page)
- `/songs/:id` (Track Show Page)