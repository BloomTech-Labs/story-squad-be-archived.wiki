Utilities used within other components.

## Utils
### typorm-connection
A function which returns the database configuration key to use depending on environment variables.

### attemptJSONParse
Attempts to parse a data string into JSON, if it fails it returns the string instead

### onlyTranscription
Returns true if the data matches the Transcription data shape

### GetRandNumber
Gets a random number between 0 and a given high

### TypeCast
Fills & returns a new object of a given class from another object

## DB-Utils
### FindMatchByID
Retrieves a match row by a matches ID & Week

### FindMatchByUID
Gets the corresponding match row of a given childId & Week

### getMaxByColumn
Given an entity and column name, will return the highest index currently in that column. For instance, if the current highest ID of any user in the database is 30, this function will return 30.