Files to validate and/or manipulate request data prior to reaching endpoints either globally or specifically by path and/or method.
### hash
Uses bcryptjs to encrypt plain-text passwords using salt rounds prior to database storage or compare encrypted passwords prior to user login. It is used for Parent login and registration.
### jwt
Validates received authorization header's json web token and finds the logged-in user's data from the database. It is used for all user restricted endpoints.
### only
This middleware further restricts endpoints to one type of user: Parent, Child, or Admin. It must be preceded by the jwt middleware.
### stripe
Creates a new Stripe customer for a new Parent user prior to any stripe routes, and saves the Stripe customer id to the Parent user data.
### validate
Globally validates received payload for fields, types, and accepted values and then copies them to a new key on the request or response.locals object prior to any endpoint. Specific transformations are restricted by path name and/or method.