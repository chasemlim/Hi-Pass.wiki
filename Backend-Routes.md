# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### session
- `POST /api/session` - login
- `DELETE /api/session` - log out

### users
- `GET /api/users` - returns user information for show and search
- `GET /api/users/:user_id` - user show
- `POST /api/users` - sign up

### songs
- `GET /api/songs` - returns songs filtered by search params
- `GET /api/songs/:id` - returns song
- `POST /api/songs` - create song
- `EDIT /api/songs/:id/edit` - edit song
- `DELETE /api/songs/:id` - remove song

### comments
- `POST /api/songs/:id/comments` - create comment on specific track
- `DELETE /api/comments/:id` - delete comment