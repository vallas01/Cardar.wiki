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
* If any fields have invalid data, the form should re-render with error messages

## Read
* /search
* /posts/:id
* A user will be able to search for a specific car that they are interested in.

### Acceptance Criteria:
* Search dropdown will be in nav bar
* The dropdown form will ask for specific information on the car and the user will fill in the optional fields.
* When submitted, a page with a list of cars, their specs, and seller will be displayed
* Seller can be selected for additional information on the searched car


## Update
* posts/:id
* A user will be able to edit their post to update any details on their car.

### Acceptance Criteria:
* Only signed in users will be able to update a post
* An edit button will be attached to posts that the user has created and will allow them to edit a post
* Users will only be able to edit posts through their user profile
* Button will direct user to a new screen asking for specific info
* Update page will have a submit and cancel button
* If any fields have invalid data, the form should re-render with error messages


## Delete
* posts/:id
* A user will be able to delete their post if they decide not to show off or sell their car anymore.

### Acceptance Criteria:
* A delete button will be attached to posts that the user has created and will allow them to delete a post
* Users will only be able to delete posts through their user profile
* Display a submit and cancel button after hitting the delete button