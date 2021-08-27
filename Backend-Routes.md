# HTML 
* `GET /` `StaticPagesController#root`

# API Endpoints 
## `sessions`
* `POST /api/session` User login
* `DELETE /api/session` User logout

## `users`
* `GET /api/users/:current_user_id` Current user show page 
* `GET /api/servers/:server_id/users` Returns all users that belong to a server
* `POST /api/users` Create a new user 
* `PATCH /api/users/:user_id` Update user information 
* `DELETE /api/users/:user_id` Delete a user 
* `GET /api/messages/:author_id` Returns messages belong to a user

## `servers`
* `GET /api/servers` Returns a list of all servers 
* `GET /api/servers/:server_id` Returns a specific server 
* `GET /api/users/:user_id/servers` Returns list of servers a user has joined 
* `POST /api/servers` Create new server
* `PATCH /api/servers/:server_id` Update a server 
* `DELETE /api/servers/:server_id` Delete a server

## `channels`
* `GET /api/servers/:server_id/channels` Return all channels on a server
* `POST /api/servers/:server_id/channels` Create a new channel
* `PATCH /api/channels/:channel_id` Edit a channel
* `DELETE /api/channels/:channel_id` Delete a channel

## `messages`
* `GET /api/channels/:channel_id/messages` Return messages belonging to a channel
* `POST /api/messages` Create a new message
* `PATCH /api/messages/:message_id` Edit a message
* `DELETE /api/messages/:message_id` Delete a message 


