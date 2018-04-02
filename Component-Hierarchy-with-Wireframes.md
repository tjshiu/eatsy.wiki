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
![Homepage](https://github.com/tjshiu/eatsy/blob/master/wireframes/Homepage.png)
![Search](https://github.com/tjshiu/eatsy/blob/master/wireframes/Search.png)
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

![productIndex](https://github.com/tjshiu/eatsy/blob/master/wireframes/Product%20Index.png)
![productForm](https://github.com/tjshiu/eatsy/blob/master/wireframes/Product%20Form.png)
![Product Show](https://github.com/tjshiu/eatsy/blob/master/wireframes/Screen%20Shot%202018-04-02%20at%203.13.11%20PM.png)

![SignIn](https://github.com/tjshiu/eatsy/blob/master/wireframes/SignIn.png)
![Register](https://github.com/tjshiu/eatsy/blob/master/wireframes/Register.png)


  