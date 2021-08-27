# HTML 
* `GET /` `StaticPagesController#root`

# API Endpoints 
## `sessions`
* `POST /api/session`
* `DELETE /api/session`

## `users`
* `GET /api/users/:current_user_id`
* `GET /api/servers/:server_id/users`
* `POST /api/users`
* `PATCH /api/users/:user_id`
* `DELETE /api/users/:user_id`
* `GET /api/servers/:server_id/users`
* `GET /api/messages/:author_id`

## `servers`
* `GET /api/servers`
* `GET /api/servers/:server_id`
* `GET /api/users/:user_id/servers`
* `POST /api/servers` 
* `PATCH /api/servers/:server_id
* `DELETE /api/servers/:server_id 

## `channels`
* `GET /api/servers/:server_id/channels`
* `POST /api/servers/:server_id/channels`
* `PATCH /api/channels/:channel_id`
* `DELETE /api/channels/:channel_id`

## `messages`
* `GET /api/channels/:channel_id/messages`
* `POST /api/messages`
* `PATCH /api/messages/:message_id`
* `DELETE /api/messages/:message_id`


