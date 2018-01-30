# HTML 
+ GET / StaticPagesController#root 

# API Endpoints 
### Users
+ POST '/api/users' from the UsersController#create in order to create a new user
+ GET '/api/user/:id' from the UsersController#show in order receive the profile page for a user
### Session
+ POST '/api/session' from the SessionsController#create in order to sign in a user
+ DELETE '/api/session' from the SessionController#destroy in order to sign out a user
### Station
+ GET '/api/stations' from the StationsController#index in order to receive all the stations for a user
+ POST '/api/stations' from the StationsController#create in order to create a new station for a user
+ DELETE '/api/station/:id' from the StationController#destroy in order to delete an entire station
+ GET '/api/station/:id' from the StationController#show in order to show the now playing page

### Bonus: Artist
+ GET '/api/artist/:id' to receive artist show page

#Frontend Routes
+ /login
+ /signup
+ /#/user/:id (shows user profile)
+ /#/stations (shows all the stations)
+ /#/station/:id (shows now playing station)
+ /#/artist/:id (shows the artist show page)

