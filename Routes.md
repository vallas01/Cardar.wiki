# Home page
* Consists of:
  * Nav Bar
  * 10 recent car posts
  * Footer
* Shows lists of cars of 10 most recent posts and nav bar at the top of the page
* Users can click on any post to see more info on the car
* Top left in navbar will have the Cardar logo
  ### Signed In User
  * User will be given an option to view their profile, add a car and a logout button in nav bar

# Nav Bar
* `GET \/`
  * Logo to direct to home page
* `GET /search`
  * Search button
  * When scrolling down to the top 10 most recent posts, the search bar will travel up to the nav bar
* `GET /users/login`
  * Login
* `GET /users/register`
  * Register
* `GET /users/logout`
  * Logout
  * Redirects to home page
  * Signed in users ONLY
* `GET /users/:id`
  * User profile icon
  * Signed in users ONLY

# /users/login
* `GET/POST /login`
  * Displays login form
  * Form will ask user to enter their username and password and submit
  * Error messages will appear if form is incorrectly filled out

# /users/register
* `GET/POST /register`
  * Displays sign up form
  * Form will ask user to enter username, password, full name, email, state, and confirmation password and submit
  * Error messages will appear if form is incorrectly filled out

# /search (READ)
* `GET /search`
  * Directs client to the search page
  * A search bar will be in the middle of screen on home page.
    * Search bar will contain specific fields to narrow down search


# /search/:id/
* `GET /search/:id/`
  * Displays all posts of a specified search
  * Only images of cars will show up
  * To display more info on a car, users will click on an image and a box will be taken to the that car post profile.

  ## /search/:id/:id(\\\d+)
  * `GET/POST /search/:id`
    * Displays a post of a specified search
    * Post will display info about car and have a comment section with a comment box. 
    * When clicked on, signed in user will be able to add a new comment.
      * Non signed in users will be redirected to the sign up form when comment box is clicked.
    * Users will also be able to edit and delete their comment dynamically.
    * Error messages will appear if comment exceeds character count.

# /users/:id
* `GET /users/:id`
  * Displays user profile form
  * Only signed in users can see profile pages
  * Profile page will contain user information and their posts.
  * Users can only find other users through posts and comments.
  * Non signed in users will be directed to sign up in order to view user profiles.

  ## /users/:id/edit
  * `GET/POST /users/:id/edit`
    * Allows user to edit information on their profile
    * Can edit the following:
      * Bio
      * Location

  ## /users/:id/posts/:id (READ)
  * `GET /users/:id/posts/`
    * displays all posts of a specific user
    * Displays image of car and related information about car.
    * Signed in users will be able to see their comments in a different color with a delete and edit button.
    * Non signed in users will see comments in black text.


# /posts/new (CREATE)
* `GET/POST /posts/new`
  * Create a new post
  * Signed in users will be given a form to fill out with specified information (Make, Model, Year, Description, Accidents, Image URL)
  * Hitting submit will redirect user to posts/:id so that they can see the result of their post
  * Error messages will appear if form is incorrectly filled out

# /posts/:id (READ)
  * `GET /posts/:id`
    * displays a post of a specific user
    * Displays image of car and related information about car.
    * Signed in users will be able to see their comments in a different color with a delete and edit button.
    * Non signed in users will see comments in black text.
    
  * `PUT/PATCH /posts/:id (UPDATE) (**DYNAMIC**)`
    * Users will be able to edit a post under the specified fields dynamically
    * Error messages will appear if form is incorrectly filled out


  * `DELETE /posts/:id (DELETE) (**DYNAMIC**)`
    * Users can choose to delete their post and will be asked to confirm whether they would like their post to be deleted upon clicking
    * Users will be able to dynamically delete their post.
    * Posts can only be deleted on their user profile.

