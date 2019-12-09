## HTML

***
* `GET` / `StaticPagesController#root`

***
## API Endpoints

***
### users
* `GET` `/api/users/:user_id` - displays a user's profile with options to navigate to difference sections of the app
* `POST` `/api/users` - user signs up
### session
* `POST` `/api/session` - user sign in 
* `DELETE` `/api/session` - user sign out
### hobbies
* `GET` `/api/hobbies` - returns all hobbies
* `GET` `/api/users/:user_id/hobbies` - returns a user's hobbies
### things
* `GET` `/api/things` - returns all things when a hobby is not selected
* `GET` `/api/things/:thing_id` - returns a things with its details
* `GET` `/api/hobbies/:hobby_id/things` - returns a collection of a hobbies things
* `GET` `/api/users/:user_id/userthings` - returns a collection of a user's saved things
* `POST` /api/users/:user_id/userthings/:thing_id - saves a thing to a user's profile
* `DELETE` `/api/users/:user_id/userthings/:thing_id` - unsaves a thing to a user's profile
### reviews
* `GET` `/api/things/:thing_id/reviews` - returns the reviews for a product
* `POST` `/api/things/:thing_id/reviews` - creates a review for a product
* `DELETE` `/api/things/:thing_id/reviews` - deletes a review for a product
* `PATCH` `/api/reviews/:review_id` - updates a review for a product