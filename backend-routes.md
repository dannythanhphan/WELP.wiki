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
* PATCH /api/biz/:bizId - Updates the business information
* DELETE /api/biz/:bizId - Deletes the business
### review
* GET /api/reviews - Returns the reviews
* POST /api/reviews - Creates a review from a user that is logged in to the specific business
* PATCH /api/review/:reviewId - Updates the user's review
* DELETE /api/review/:reviewId - Deletes the user's review