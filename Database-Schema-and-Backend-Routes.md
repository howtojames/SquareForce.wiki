## Database Schema

![Screenshot 2024-01-03 at 10 49 21 AM](https://github.com/howtojames/SquareForce/assets/97144248/893c9780-6fd2-4232-a8bb-23f8c9c85425)


## Backend Routes

### Users
`GET /api/users/`

* Returns the information for all users


`GET /api/users/:id`

* Returns the information for one user


### Sessions
`GET /api/auth/`

* Returns the information for the logged in user

`POST /api/auth/signup`

* Signs a new user up

`POST /api/auth/login`

* Logs in a user

`DELETE /api/auth/`

* Logs out a user


### Products
`GET /api/Products/`

* Returns the information for all Products, for users and non-users

`GET /api/users/Products`

* Returns the information for all Products a user is selling

`POST /api/users/Products`

* Creates a new product for the from the logged in user.

`PUT /api/users/Products`

* Edit a existing product detail for the from the logged in user.

`DELETE /api/users/Products`

* Delete a existing product detail for the from the logged in user.

### Cart Products

`GET /api/users/CartProducts`

* Returns the all Products in a logged-in user's Shopping Cart

`POST /api/users/CartProducts`

* Adds a new Product to the Shopping Cart

`PUT /api/users/CartProducts`

* Edit the quantity of a Product in a logged-in user's Shopping Cart

`DELETE /api/users/CartProducts`

* Delete an existing Product form the from the logged in user's Shopping Cart.








