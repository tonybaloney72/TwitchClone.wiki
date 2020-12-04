# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
### `users`
* `GET /api/users` - go to users channel and see stream/chat
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/users` - log out

### `clips`
* `GET /api/clips` - return clips specific to channel
* `POST /api/clips` - upload clips to specific channel
* `GET /api/clips/:clip_id` - return clip

### `follows`
* `POST /api/follows/:username` - follow a channel
* `DELETE /api/follow/:username` - unfollow a channel

### `messages`
* `GET /api/messages/` - get messages for chat
* `POST /api/messages/` - send a message to chat

