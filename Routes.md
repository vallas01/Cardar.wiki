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

# /users/:id
Displays user profile form
* GET /users/:id
* Only signed in users can see profile pages
* Profile page will contain user information and their posts.
* Users can only find other users through posts and comments.
* Non signed in users will be directed to sign up in order to view user profiles.

# /posts
Displays all posts of a specified search

## /posts/:id
Displays a post and allows user who owns it to edit
* GET /post/:id
* PUT /post/:id