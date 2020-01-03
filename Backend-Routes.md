# HTML
* GET / StaticPagesController#root - will return homepage/html page
# users 
* GET /api/users - returns your own user info page
* POST /api/users - sign up
# session
* POST /api/session - log in
* DELETE /api/session - log out
# events
* GET /api/events - returns relevant events by city selected (filtered by data/params)
* GET /api/events/:id - returns event
* POST /api/events - creates an event
* PATCH /api/events/:id - edit a event
* DELETE /api/events/:id - remove a event
# hosting
* GET /api/hosting - returns info page about how to become a host
# about
* GET /api/about - return info page about website
