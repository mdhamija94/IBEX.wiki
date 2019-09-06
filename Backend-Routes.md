# Backend Routes

## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - sign up

### `session`

* `POST /api/session - log in`
* `DELETE /api/session - log out`

### `sneakers`
* `GET /api/sneakers` - returns relevant sneakers (filtered by data/params)
* `GET /api/sneakers/:id` - returns sneaker

### `listings`
* `GET /api/sneakers/:id/listings/:listing_id` - returns individual listing on a sneaker product page

### `shopping_cart`
* `GET /api/user/:id/cart` - returns all listings in user's cart
* `POST /api/user/:id/cart` - adds listing to a user's cart
* `DELETE /api/user/:id/cart/:listing_id` - deletes an individual listing from user's cart