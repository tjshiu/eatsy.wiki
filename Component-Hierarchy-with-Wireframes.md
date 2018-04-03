## Component Hierarchy with Wireframes

### Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

### NavBar
* `NavBar`
  * Components
    * `SessionButtonsContainer` + `SessionButtons` + `ShoppingCart`
       * State: `session`
    * `SearchContainer` + `Search`

**Note**: All other components are rendered inside of MainPage

### Homepage
* `ProductIndexContainer` + `ProductIndex`
  * Route: `/#/`
  * State: `products`
  * Components
    * `ProductIndexItem`
        *State: `product[:id]`
* `Search Container` + `SearchForm`
* `Splash`

![Homepage](https://github.com/tjshiu/eatsy/blob/master/wireframes/Hompage.png)
![Search](https://github.com/tjshiu/eatsy/blob/master/wireframes/Search.png)

### Products
* `ProductIndexContainer` + `ProductIndex`
  * Route: `/#/products`
  * State: `products`
  * Components
    * `ProductIndexItem`
        * State: `product[:id]`
* `SearchContainer` + `SearchNarrowForm`
  * Route: `/#/products`
  * State: `search`

![Product Index](https://github.com/tjshiu/eatsy/blob/master/wireframes/Product%20Index.png)

* `ProductShowContainer` + `ProductShow`
  * Route: `/#/product/:productId`
  * State: `product[:id]`
  * Components
    * `ProductShowOverview`
       * State: `product[:id]`
    * `ProductShowDescription`
       * State: `product[:id]`
* `ShoppingCartFormContainer` + `ShoppingCartForm`
  * Route: `/#/product/:productId`
  * State: `product[:id]`
* `ReviewIndexContainer` + `Review Index`
  * Route: `/#/product/:productId`
  * State: `product[:id]`
  * Components
    * `ReviewIndexItem`
        * State: `product[:id]`

![Product Show](https://github.com/tjshiu/eatsy/blob/master/wireframes/Product%20Show.png)

* 'ReviewFormContainer + ReviewForm
  * Route: `/#/product/:productId`
  * State: `product[:id]`

![Review Form](https://github.com/tjshiu/eatsy/blob/master/wireframes/Product%20Show%20lower%20half%20with%20Review%20Form.png)

* `CreateProductContainer` + `CreateProductForm`
  * Route: `/#/product/new`
  * State: `product`
  * Components
     * `AddPhotoComponent`
         * State: `product`

![CreateProduct](https://github.com/tjshiu/eatsy/blob/master/wireframes/Create%20a%20Product.png)

### User 
![User Show](https://github.com/tjshiu/eatsy/blob/master/wireframes/User%20Show.png)
![Create User](https://github.com/tjshiu/eatsy/blob/master/wireframes/Create%20User.png)

### Session
![SignIn](https://github.com/tjshiu/eatsy/blob/master/wireframes/Create%20Session.png)


### Shopping Cart
![Shopping Cart](https://github.com/tjshiu/eatsy/blob/master/wireframes/Shopping%20Cart.png)






  