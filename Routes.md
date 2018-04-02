# Routes

## HTML
* GET / StaticPagesController#root

## API EndPoints
### Users
* GET /api/users/:id -returns users info
* POST /api/users -register

### Session
* POST /api/session -Log In
* DELETE /api/session -Log out

### Products
* GET /api/products -All Products
* GET /api/products/:id -A product
* POST /api/products -Create a Product
* PATCH /api/products/:id -edit a product
* DELETE /api/products/:id

### Reviews
* GET /api/products/:product_id/reviews -Reviews
* POST /api/products/:product_id/reviews -Create a review
* DELETE /api/products/:product_id/reviews/:id -Delete a review

### Shopping Cart
* GET /api/users/:user_id/shoppingCart -return all the users shoppingCart items

## Frontend Routes
* / homepage
* /signin
* /register
* /products - Index of Products
* /products/:productId - product show
* /product/new - create a product
* /product/:productId/edit - update a product 
* /user/:userId/shoppingCart - shows shopping cart items