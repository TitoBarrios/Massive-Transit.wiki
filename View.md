This class represents the view of the application (following MVP pattern), it interacts with the user by console. It has an Scanner object to read the data that the user writes and some methods to show messages and read the data.
# Attributes
- -Scanner **console**: Java object, using its methods it can read the messages from the user.
# Constructor
Creates a new View and a new Scanner object.  
No parameters.
# Methods
## + void showMessage
Shows a message to the user with a line break at the end.
- Parameters
  - String **message**: The message which will be displayed.
## + void showCurrentLineMessage
Shows a message to the user with no line break.
- Parameters
  - String **message**: The message which will be displayed.
## + String readData
Returns the message read in console.
- return **data**: The message that the user wrote and Scanner read.
## + int readNumber
Returns a number read in console.
- return **number**: The number that the user wrote and Scanner read.
- Throws
  - **NumberFormatException**: When the doesn't write an integer number.