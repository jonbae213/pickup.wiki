## HTML

***
* `GET` / `StaticPagesController#root`

***
## API Endpoints

***
### users
* `GET` `/api/users` - displays a user's profile with options to navigate to difference sections of the app
* `POST` `/api/users` - user signs up
### session
* `POST` `/api/session` - user sign in 
* `DELETE` `/api/session` - user sign out
### communities
* `GET` `/api/users/:user_id/communities` - returns a user's communities
### products
* `GET` `/api/products/:product_id` - returns a product with its details
* `GET` `/api/communities/:community_id/products` - returns a collection of a communities products
* `GET` `/api/users/:user_id/userproducts` - returns a collection of a user's saved products
* `POST` /api/users/:user_id/userproducts/:product_id - saves a product to a user's profile
* `DELETE` `/api/users/:user_id/userproducts/:product_id` - unsaves a product to a user's profile
### reviews
* `GET` `/api/products/:product_id/reviews` - returns the reviews for a product
* `POST` `/api/products/:product_id/reviews` - creates a review for a product
* `DELETE` `/api/products/:product_id/reviews` - deletes a review for a product