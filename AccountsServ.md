This class is used to manage everything about the accounts.

## Constructor
This class is being used on a static way, so it uses the default constructor.

## Methods
### + static boolean isIdAvailable
Checks if an id is currently being used.
- Parameters
  - **String** id: The id to be checked.
- Returns: The boolean representing if the id is available.

### + static Account searchAccount
Returns the account that has the id selected.
- Parameters
  - **String** id: The id of the account to be found.

### + static void setTicketAvailability
Sets the availability of a ticket in every user (this works like that because the user's tickets are a copy of the original).
- Parameters
  - **Ticket** ticket: The ticket to be checked.
  - **boolean** availability: The new availability of the ticket.