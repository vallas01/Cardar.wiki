# Home page
* GET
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
* Logo to direct to home page
  * GET \/
* Search button
  * GET /search
  * When scrolling down to the top 10 most recent posts, the search bar will travel up to the nav bar
* Login
  * GET /login
* Register
  * GET /register
* Logout
  * GET /logout
  * Redirects to home page
  * Signed in users ONLY
* User profile icon
  * GET /users/:id
  * Signed in users ONLY

# /login
Displays login form
* GET/POST /login
* Form will ask user to enter their username and password and submit
* Error messages will appear if form is incorrectly filled out

# /register
Displays sign up form
* GET/POST /register
* Form will ask user to enter username, password, full name, email, state, and confirmation password and submit
* Error messages will appear if form is incorrectly filled out

# /search (READ)
* GET /search
* Directs client to the search page
* A search bar will be in the middle of screen on home page.
  * Search bar will contain specific fields to narrow down search


# /search/:id/
Displays all posts of a specified search
* GET
* Only images of cars will show up
* To display more info on a car, users will click on an image and a box will be taken to the that car post profile.

  ## /search/:id/:id(\\\d+)
  Displays a post of a specified search
  * GET/POST /post/:id
  * Post will display info about car and have a comment section with a comment box. 
  * When clicked on, signed in user will be able to add a new comment.
    * Non signed in users will be redirected to the sign up form when comment box is clicked.
  * Users will also be able to edit and delete their comment dynamically.
  * Error messages will appear if comment exceeds character count.

# /users/:id
Displays user profile form
* GET /users/:id
* Only signed in users can see profile pages
* Profile page will contain user information and their posts.
* Users can only find other users through posts and comments.
* Non signed in users will be directed to sign up in order to view user profiles.

  ## /users/:id/edit
  Allows user to edit information on their profile
  * GET/POST /users/:id/edit
  * Can edit the following:
    * Bio
    * Location
    * 

  ## /users/:id/posts/:id (READ)
  * GET /users/:id/posts/:id
  * displays a post of a specific user
  * Displays image of car and related information about car.
  * Signed in users will be able to see their comments in a different color with a delete and edit button.
  * Non signed in users will see comments in black text.
    
    ### /users/:id/posts/:id (UPDATE) (**DYNAMIC**)
    * PUT/PATCH /users/:id/posts/:id
    * Users will be able to edit a post under the specified fields dynamically
    * Error messages will appear if form is incorrectly filled out

    ###  /users/:id/posts/:id (DELETE) (**DYNAMIC**)
    * DELETE /users/:id/posts/:id
    * Users can choose to delete their post and will be asked to confirm whether they would like their post to be deleted upon clicking
    * Users will be able to dynamically delete their post.
    * Posts can only be deleted on their user profile.


# /posts/new (CREATE)
Create a new post
* GET/POST /posts/new
* Signed in users will be given a form to fill out with specified information (Make, Model, Year, Description, Accidents, Image URL)
* Hitting submit will redirect user to profile page
* Error messages will appear if form is incorrectly filled out

