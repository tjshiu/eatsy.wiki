# Routes

## ```HTML```
* ```GET /``` StaticPagesController#root

## API EndPoints
### ```Users```
* ```GET /api/users/:id``` -returns users info
* ```POST /api/users``` -register

### ```Session```
* ```POST /api/session``` -Log In
* ```DELETE /api/session``` -Log out

### ```Products```
* ```GET /api/products``` -All Products
* ```GET /api/products/:id``` -A product
* ```POST /api/products``` -Create a Product
* ```PATCH /api/products/:id``` -Edit a product
* ```DELETE /api/products/:id``` -Delete a product

### ```Reviews```
* ```GET /api/reviews``` -Reviews
* ```POST /api/products/:product_id/reviews``` -Create a review
* ```PATCH /api/reviews/:id``` - Update/Edit a review
* ```DELETE /api/reviews/:id``` -Delete a review

### ```Shopping Cart```
* ```GET /api/shoppingCart``` -return current user's shoppingCart items

### ```Search```
* ```GET /api/search/``` -Returns items in the search

## Frontend Routes
* ```/``` homepage - includes a splash, and indexes some products
* ```/signin```
* ```/register```
* ```/products``` - Index of Products
* ```/products/:productId``` - product show
* ```/product/new``` - create a product
* ```/product/:productId/edit``` - update a product 
* ```/shoppingCart``` - shows shopping cart items