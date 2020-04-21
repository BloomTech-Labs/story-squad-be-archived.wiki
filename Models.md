In TypeScript, Models determine the type and field restrictions for objects/functions
## common
Model for factories used to create other components.
#### Middleware
Model for Express Middleware factory. Takes an options object and returns function shaped `(req, res, next) => void`.
## dto
Data Transfer Objects (DTO) are classes with optional field validation used to validate and transform received payload.
#### admin
DTO for Admin user login and registration payload.
#### auth
DTO for Parent user login and registration payload.
#### canon
DTO for Admin creating new activity with week number and base64 encoded PDF.
#### child
DTO for Parent updating Child information and Child updating activity progress.
#### cohort
DTO for Admin to update cohort name, activity, and week number
#### stripe
DTO for Parents to add credit card , get card info, and change a Child's subscription status
## internal
Interfaces used by internal components.
#### Activities
Interface for assigning Cohort dueDates and Child progress
#### JWT
Interface for assigning user authorization token content. Contains parentID, childID, or adminID.