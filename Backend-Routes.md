# HTML 
* `GET /` `StaticPagesController#root`

# API Endpoints 
## `sessions`
* `POST /api/session` User login
* `DELETE /api/session` User logout

## `users`
* `GET /api/users/:id` returns user and relevant user info
* `POST /api/users` create new user then redirects to user page 
* `PATCH /api/users/:id` edit user info 
* `DELETE /api/users/:id` delete user 

## `servers`
* `GET /api/servers` Returns a list of all servers 
* `GET /api/servers/:server_id` Returns a specific server 
* `GET /api/users/:user_id/servers` Returns list of servers a user has joined 
* `POST /api/servers` Create new server
* `PATCH /api/servers/:server_id` Update a server 
* `DELETE /api/servers/:server_id` Delete a server

## `channels`
* `GET /api/channels/:id` returns a channel and it's messages
* `POST /api/channels` creates new channel
* `PATCH /api/channels/:id` edit specific channel
* `DELETE /api/channels/:id` deletes a channel 

## `messages`
* `POST /api/messages` creates a new message 
* `PATCH /api/messages/:id` edit a message
* `DELETE /api/messages/:id` delete a message 

## `direct_messages`
* `GET /api/users/:user_id/direct_messages` returns all direct messages belonging to a user 
* `POST /api/direct_messages` create a new direct message


