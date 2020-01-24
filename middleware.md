Files to validate and/or manipulate request data prior to reaching endpoints either globally or specifically by path and/or method.
### hash
Uses bcryptjs to encrypt plain-text passwords using salt rounds prior to database storage or compare encrypted passwords prior to user login. It is used for Parent login and registration.
### jwt
Validates received authorization header's json web token and finds the logged-in user's data from the database. It is used for all user restricted endpoints.
### only
This middleware further restricts endpoints to one type of user: Parent, Child, or Admin. It must be preceded by the jwt middleware.
### stripe
#### with the public test, stripe key.

### validate
#### to validate all steps of registeration, login,payment, subscribe.