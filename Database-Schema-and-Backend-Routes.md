## Database Schema

![Screenshot 2024-01-03 at 9 13 43 AM](https://github.com/howtojames/SquareForce/assets/97144248/925a4f59-6935-46b3-8f54-f52d695120bd)


##Backend Routes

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

