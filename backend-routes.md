# Backend Routes

## HTML

* GET / StaticPagesController#root
## API Endpoints

### users
* GET /api/users - Returns the user information of reviews made
* POST /api/users - Sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### business
* GET /api/bizs - Returns business information and reviews made on the business
* POST /api/bizs - Creates business
* PATCH /api/biz/:biz_id - Updates the business information
* DELETE /api/biz/:biz_id - Deletes the business
### review
* GET /api/reviews - Returns the reviews
* POST /api/reviews - Creates a review from a user that is logged in to the specific business
* PATCH /api/review/:review_id - Updates the user's review
* DELETE /api/review/:review_id - Deletes the user's review