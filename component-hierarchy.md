## Functional Component Hierarchy
  - Root 
    - App 
      - Navigation Bar 
      - Main Page 
      - Footer

## Navigation Bar 
   - Components 
     - SessionButtonsContainer + SessionButtons
       - If logged in ('/#/stations' is the default page after logging in)
         + A button to show the now playing station for the current user
         + A button to show ALL the stations for a user
         + A button to show the user profile page
         + Search function
       - If not logged in ('/signup') or ('/login')
         + Default page will be to sign up 
         + There will be a button to show a login page if the user already has an account

## Main Page 
   - Components if logged in
     - StationsIndexContainer + StationsIndex + StationsIndexItem
       + Route: /#/stations is the default page after logging in!
       + State: stations and users
     - StationsShowContainer + StationsShow
       + Route: /#/station/:id is the show page
       + State: station and user
     - UserProfileContainer + UserProfile
       + Route: /#/user/:id
       + State: user
   - Components if logged out 
     - SessionFormContainer + SessionForm
       + Route: /#/signup or /#/login
      

## Footer
   - Components 
     - MediaPlayerContainer + MediaPlayerButtons 
       - If logged in
         + The Media Player footer will show ( <<  ||  >> ) as well as links to my Github and LinkedIn
       - If logged out
         + The footer will only show links to my Github and LinkedIn