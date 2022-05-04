API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Posts

***
* A logged in user may update their comments without causing a redirect or refresh
   * `PUT /comments/:id`
*  A logged in user may update their post without causing a redirect or refresh
   *  `PUT /posts/:id`
*  A logged in user may delete their post without causing a redirect or refresh
   *  `DELETE /posts/:id`