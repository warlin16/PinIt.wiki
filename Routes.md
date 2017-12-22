# Frontend Routes
  * `/login`
  *  `pinit.com` - Plan this to be sign up page and on successful sign up re-render the feed
  *   `/users/:userid` - Users show page
  *   `/boards/new` - Creating a board
  *   `/boards` - Board index && also current user show page
  *   `/boards/:boardid` - Board show page 
  *   `/boards/:boardid/edit` - Board edit page
  *   `/pins/` - Pins index as well as current user show page
  *   `/pins/:pinsid` - Pins show page
  *   `/pins/:pinsid/edit` - Pins edit page
# API Endpoints

##  `Users`
  * `GET /api/users` - Returns the user information for the Search
  * `POST /api/users` - sign up

##  `boards`
  * `GET /api/boards` - returns boards depending on params
  * `GET /api/boards/:id` - returns specific board
  * `POST /api/boards` - creates a board
  * `PATCH /api/boards/:id` - Edit a board title or description
  * `DELETE /api/boards/:id` - Deletes a board

##  `pins`
  * `GET /api/pins` - returns pins depending on params
  * `GET /api/pins/:id` - returns specific pin
  * `POST /api/pins` - creates a pin
  * `PATCH /api/pins/:id` - Edit a pin title or description
  * `DELETE /api/pins/:id` - Deletes a pin

##  `follows`
  * `GET /api/user/followers` - returns users following that user
  * `GET /api/user/following` - returns users the user is following
  * `POST /api/user/follow` - follow a user
  * `DELETE /api/user/follow` - unfollow a user