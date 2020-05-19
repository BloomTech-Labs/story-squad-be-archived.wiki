Files for the creation of database table schema, data migrations, and table seeding.
## entity
This folder contains the classes that dictate table structure for a TypeORM configured database.
#### Admin
Defines a table containing Admin user data. Each entry contains a numerical, auto-generated id primary key, unique email address, encrypted password, role of 'admin' or 'moderator', and a boolean indicating if the user's password must be reset.
#### Canon
Defines a table containing Child user's weekly reading and creative content submission instructions. Each entry contains a numerical week number as the primary key, a base64 encoded PDF, and a dyslexic friendly base64 encoded PDF.
#### Child
Defines a table containing Child user data. Each entry contains a numerical, auto-generated id primary key, Parent table foreign key, Cohort table foreign key, username, school grade number, subscription boolean indicating current enrollment, ["preferences" prefixed sub-table](#preferences), ["progress" prefixed sub-table](#progress), and Submissions table relations array.
#### Cohort
Defines a table containing Cohort child-group data. Each entry contains a numerical, auto-generated id primary key, name, week number, current activity name, ["dueDates" prefixed sub-table](#duedates), and Child table relations array.
#### DueDates
Defines "dueDates" pre-fixed columns added to each Cohort (a column reading becomes dueDatesReading on the Cohort table). Contains dates reading, writing, and submission indicating due-dates of the steps in the child's weekly game-cycle.
#### Emojis
Used to contain every emoji feedback submission given to a child's submission throughout the voting period.
#### Illustrations
Contains illustration submissions posted for a weekly match.
#### Matches
Used to hold the match data of who is going up against who
#### Pages
A class used to contain the pages inside a story submission
#### Parent
Defines a table containing Parent user data. Each entry contains a numerical, auto-generated id primary key, Child foreign key array, unique email address, encrypted password, and string id for stripe payment platform.
#### Preferences
Defines "preferences" pre-fixed columns added to each Child (a column dyslexia becomes preferencesDyslexia on the Child table). Contains a boolean dyslexia indicating which PDF to load from Canon table.
#### Progress
Defines "progress" pre-fixed columns added to each Child (a column reading becomes progressReading on the Child table). Contains booleans reading, writing, and submission indicating completion of the steps in the child's weekly game-cycle.
#### Stories
Contains story submissions posted for a weekly match.
#### Versus
Contains 1 on 1 matches of individual illustrations and stories paired against each-other, with a join table to point to the matching children (commonly generated as versus_children_child).

## migrations
This folder contains instructions for reshaping table schema and altering old database entries to fit the new schema.