Sample State
```javascript
{
  entities: {
   products: {
     1: {
       id: 1,
       productName: "Salmon Dinner"
       overview: "Light, hearty, and delicious fresh caught Salmon",
       description: "Enjoy a evening meal of salmon cooked fresh for you at your own home. We bring all the ingredients and help make something that you and your family will enjoy.",
       size: "Dinner for four",
       cost: 50.00,
       images: [2],
       reviews: []
    },
     2: {
       id: 2,
       productName: "Brunch Special for two"
       overview: "Quirky brunch special for two",
       description: "We come in and create a meal that you and someone special will enjoy with a few surprises.",
       size: "2",
       cost: 30.00,
       images: [1],
       reviews: [1, 2]
    }
   },
   images {
     1: {
       id: 1
       productId: 1
       imageUrl: "salmondinnner.com"
     }
     2: {
       id: 2
       productId: 2
       imageUrl: "brunchspecial.com"
     }
   },
   reviews {
     1: {
       id: 1
       userId: 2
       productId: 1
       rating: 5
       comments: "Where are my dragons?"
     }
     2: {
       id: 2
       userId: 1
       productId: 2
       rating: 1
       comments: "White Walkers"
     }
   },
   users: {
     1: {
       id: 1,
       username: "JonSnow"
       imageUrl: "ironking.com/img"
       shoppingCart: {1:1, 2:2}
    },
    2: {
       id: 2,
       username: "Dany"
       imageUrl: "ironking.com/dragons"
       shoppingCart: {3: 1}
    }
   },
   shoppingCart: {
     1: {
        id: 1
        userId: 1
        productId: 1
        quantity: 1
     }
     2: {
        id: 2
        userId: 1
        productId: 2
        quantity: 2
     }
     3: {
        id: 3
        userId: 1
        productId: 2
        quantity: 1
     }
   }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    productForm: ["Cannot be blank!"],
  },
  sessions: {
    currentUser: {
      id: 2,
      username: "Dany",
      imageUrl: "ironking.com/dragons"
      shoppingCart: {3: 1} 
    }
  }
}





```
