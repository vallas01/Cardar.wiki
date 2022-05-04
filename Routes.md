# /login
Displays login form
* GET /login
* POST /login

# /signup
Displays sign up form
* GET /signup
* POST /signup

# /
* Shows lists of cars of 10 most recent posts and nav bar at the top of the page containing a search bar and sign in/sign up/user icons.
* 

# User Stories

## Create
* /posts/add
* A signed in user should be able to create a new post to sell and/or show off their car.

### Acceptance Criteria:
* Only signed in users will be able to create a new post
* Button in nav bar that will allow user to create a new post
* Button will direct user to a new screen asking for specific info
* Creation page will have a submit and cancel button

## Read
* /search
* A user will be able to search for a specific car that they are interested in.

### Acceptance Criteria:
* Search dropdown will be in nav bar
* The dropdown form will ask for specific information on the car and the user will fill in the optional fields.


## Update
* /posts/:id
* A user will be able to edit their post to update any details on their car.

### Acceptance Criteria:


## Delete
* /posts
* A user will be able to delete their post if they decide not to show off or sell their car anymore.

### Acceptance Criteria: