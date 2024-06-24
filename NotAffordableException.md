This class extends the java "Exception" class, it throws when there is not enough money to buy a ticket.

## Constructor
### NotAffordableException(String message)
- Parameters
  - **String** message: The error message to be displayed.

## Methods
### + static String defaultMessage
Returns a default constructed message to describe the error.
- Parameters
  - **User** customer: The user that tried to buy a ticket.
  - **int** price: The price of the ticket.
- Returns: Error default message.