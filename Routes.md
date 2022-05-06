# /login
Displays login form
* GET/POST /login
* Form will ask user to enter their username and password and submit
* Error messages will appear if form is incorrectly filled out

# /signup
Displays sign up form
* GET/POST /signup
* Form will ask user to enter username, password, full name, email, state, and confirmation password and submit
* Error messages will appear if form is incorrectly filled out

# /
* GET /
* Home page
* Shows lists of cars of 10 most recent posts and nav bar at the top of the page containing a sign in/sign up/user icons.
* A search bar will be in the middle of screen.
  * Search bar will contain specific fields to narrow down search
* When scrolling down to the top 10 most recent posts, the search bar will travel up to the nav bar
* Users can click on any post to see more info on the car
* Top left in navbar will have the Cardar logo
  ### Signed In User
  * User will be given an option to view their profile, add a car and a logout button in nav bar

# /users/:id
Displays user profile form
* GET /users/:id
* Only signed in users can see profile pages
* Profile page will contain user information and their posts.
* Users can only find other users through posts and comments.
* Non signed in users will be directed to sign up in order to view user profiles.

  ## /posts/:id
  * GET
  * displays a post of a specific user
  * Displays image of car and related information about car.
  * Signed in users will be able to see their comments in a different color with a delete and edit button.
  * Non signed in users will see comments in black text.
    
    ### /posts/:id/edit
    * GET/POST
    * Users will be able to edit a post under the specified fields dynamically
    * Error messages will appear if form is incorrectly filled out

    ###  /posts/:id/delete
    * GET/POST
    * Users can choose to delete their post and will be asked to confirm whether they would like their post to be deleted upon clicking
    * Users will be able to dynamically delete their post.
    * Posts can only be deleted on their user profile.


# /posts/new
Create a new post
* GET/POST
* Signed in users will be given a form to fill out with specified information (Make, Model, Year, Description, Accidents, Image URL)
* Hitting submit will redirect user to profile page
* Error messages will appear if form is incorrectly filled out

# /posts/:id/
Displays all posts of a specified search
* GET
* Only images of cars will show up
* To display more info on a car, users will click on an image and a box will be taken to the that car post profile.

  ## /posts/:id/:id(\\d+)
  Displays a post of a specified search
  * GET/POST /post/:id
  * Post will display info about car and have a comment section with a comment box. 
  * When clicked on, signed in user will be able to add a new comment.
    * Non signed in users will be redirected to the sign up form when comment box is clicked.
  * Users will also be able to edit and delete their comment dynamically.
  * Error messages will appear if comment exceeds character count.