## HTML

***
* GET / StaticPagesController#root

***
## API Endpoints

***
### users
* GET /api/users - displays a user's profile with options to navigate to difference sections of the app
* POST /api/users - user signs up
### session
* POST /api/session - user sign in 
* DELETE /api/session - user sign out
### products
* GET /api/communities/:community_id/products - returns a collection of a communities products
* GET /api/users/:user_id/userproducts - returns a collection of a user's saved products
* POST /api/products - creates product


* GET /api/users/:user_id