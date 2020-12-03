## HTML
* Get/StaticPagesController#root

## API Endpoints
### ```users```
* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up

### ```session```
* POST /api/session - log in
* DELETE /api/session - log out

### ```channels```
* GET /api/channels - returns relevant channel (filtered by data/params)
* GET /api/channel/:id - returns channel
* POST /api/channel - creates a channel
* PATCH /api/channel/:id - edit a channel
* DELETE /api/channel/:id - remove a channel

### ```likes```
* POST /api/channel/: channel_id/likes - like a channel
* DELETE /api/channel/: channel_id/likes - unlike a channel
