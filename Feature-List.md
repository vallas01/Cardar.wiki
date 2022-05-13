# MVP

### 1. User Profile
* Users can login, create account, delete account, edit account, and logout
* Can view other user's posts without login (get requests)
* When they logout they are redirected to home page
* Must authenticate user when making a post or edit
* After user sign-in/sign-up user will be redirected to their profile page
* User Profile can be returned in any users (signed-in or not) search


### 2. Car Posts
* Signed-in users can edit their car posts, and comment on other users' car posts
* Signed-in users can create car posts using car posts form
* Posts can be returned in any users (signed-in or not) search
* Users can edit their own comments when signed-in
* A signed-in user can click on another user's profile through their post, and view the user's profile
* A nonsigned-in user will be redirected to sign-in page after clicking on another user's profile through their post
* A signed-in user can click on another user's profile through their comment, and view the user's profile
* A nonsigned-in user will be redirected to sign-in page after clicking on another user's profile through their comment

### 3. Search
* Can search for posts through a nav bar without needing to sign-in, and redirects the user to a search results page
* User can provide an input and the server will run a query to match that keyword with any post that has the keyword in the make, model, and color fields of the Post model.
* When results are shown, the user will be able to click on the results, and it will redirect them to the specified post route.
* If no results are found, the user will not see any posts.
* Search bar will be in the nav bar, which is accessible at any time for the user, no matter which route they are on when navigating through the app.

### 4. Home Page
* Lists top ten most recent car posts from newest to oldest
* When user (signed-in or not) clicks on a post the whole car post is displayed as a popup over the home page with information on the selected car
* Signed-in users will be redirected to a form to post a car when they press the "POST" button in nav
* Nav bar will be displayed on the top of all pages
* Sign-in and sign-up button will redirect nonsigned-in users to each route
* After sign-in/sign-up a button to logout will replace the sign-in/sign-up buttons
* A signed-in user will have a button in the nav to add a post, the button will redirect the user to a new page with a create post form


### 5. Bonus
* Upvotes on posts will be displayed next to each post on the home page
* Upvoting without signing-in will redirect the user to sign-in
* Signed-in users can upvote a post or comment
* User can type out a search and be redirected to a page with all results that match that string


