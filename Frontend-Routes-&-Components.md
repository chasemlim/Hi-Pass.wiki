# Frontend Routes and Components

- Root
    - App
        - NavBar
        - MainPage
        - AudioPlayer
## Home
- /
    - SongIndex

## Login/Sign Up
- /login
    - SessionForm
- /signup
    - SessionForm
## Home
- /stream
    - SongIndex
        - SongIndexItem
- /:username
    - ProfileIndex
        - SongIndexItem
- /:username/:title
    - SongShow
    - SongIndexItem
    - CommentsFrom
    - CommentsContainer
- /upload
    - SongForm

## Summary

- /login
- /signup
- /upload (Track Create Page)
- /stream (User Home Landing Page)
- /:username (User Home Page)
- /:username/:title (Track Show Page)