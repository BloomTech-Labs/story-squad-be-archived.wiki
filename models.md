In TypeScript, Models determine the type and field restrictions for objects/functions
## common
Model for factories used to create other components.
#### Middleware
Model for Express Middleware factory. Takes in options and returns function shaped `(req, res, next) => void`.
## dto
Data Transfer Object are classes with optional field validation used to validate/shape received payloads.
##### auth: login and register validator
##### canon: for stripe
##### child: child info validator
##### stripe: add card , card info, subscription status

## internal
##### parent, child jwt