In TypeScript, Models determine the type and field restrictions for objects/functions
## common
Model for factories used to create other components.
#### Middleware
Model for Express Middleware factory. Takes an options object and returns function shaped `(req, res, next) => void`.
## dto
Data Transfer Object are classes with optional field validation used to validate and transform received payload.
##### auth: login and register validator
##### canon: for stripe
##### child: child info validator
##### stripe: add card , card info, subscription status

## internal
##### parent, child jwt