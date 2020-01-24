Files for the creation of database table schema, data migrations, and table seeding.
### entity
This folder contains the classes that dictate table structure for a TypeORM configured database.
* Admin - Defines a table containing Admin user data. Each entry contains a numerical, auto-generated id primary key, unique email address, encrypted password, role of 'admin' or 'moderator', and a boolean indicating if the user's password must be reset.
* Canon - Defines a table containing Child user's weekly reading and creative content submission instructions. Each entry contains a numerical week number as the primary key, a base64 encoded PDF, and a dyslexic friendly base64 encoded PDF.
* Child - Defines a table containing Child user data. Each entry contains a numerical, auto-generated id primary key, Parent table foreign key, unique username, week number, school grade number, preferences prefixed sub-table, subscription boolean indicating current enrollment, and Submissions table foreign key.
* Parent - Defines a table containing Parent user data. Each entry contains a numerical, auto-generated id primary key, Child foreign key array, unique email address, encrypted password, and string id for stripe payment platform.
* Preferences - Defines 'preferences' pre-fixed columns added to each Child (a column dyslexia becomes preferencesDyslexia on the Child table). Contains a boolean dyslexia indicating which PDF to load from Canon table.
* Submissions - Defines a table containing Child users' weekly creative content submissions. Each entry contains a numerical, auto-generated id primary key, Child table foreign key, numerical week number, dataURL encoded image of story submission, text transcription of the story submission image, and dataURL encoded image of illustration submission.
### migrations
This folder contains instructions for reshaping table schema and altering old database entries to fit the new schema.