HTML
----

-   `GET / StaticPagesController#root`

API Endpoints
----------------------------------------------------------------------------------

### `Users`

-   `GET /api/users` - returns users who have written reviews and rated business
-   `GET /api/users/:id` - returns a users profile page
-   `POST /api/users` - returns a form to sign up new user

### `Session`

-   `POST /api/session` - logs in user
-   `DELETE /api/session` - logs out user

### `Businesses`

-   `GET /api/businesses` - grabs index of businesses according to the request
-   `GET /api/businesses/:id` - returns a business profile page

### `Reviews`

-   `GET /api/reviews` - grabs index of all reviews for a particular business, with option to filter
-   `GET /api/reviews/:id` - grabs the specific review for a user to either update or delete
-   `POST /api/reviews` - creates and saves a new review
-   `PATCH /api/reviews/:id` - updates/edits the review, only accessible to the user who wrote it
-   `DELETE /api/reviews/:id` - deletes the review, only accessible to the user who wrote it