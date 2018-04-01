## Component Hierarchy with Wireframes

### Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer

### NavBar
* NavBar
  * Components
    * SessionButtonsContainer + SessionButtons + ShoppingCart
       * State: session
    * SearchContainer + Search

**Note**: All other components are rendered inside of MainPage

### Products
* ProductIndexContainer + ProductIndex
  * Route: /#/dashboard
  * State: products
  * Components
    * ProductIndexItem
        *State: Product[:id]
* ProductShowContainer + ProductShow
  * Route: /#/product/:productId
  * State: product[:id]
  * Components
    * ProductIndexItem
        *State: Product[:id]
  