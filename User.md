This class represents an object "User" that can interact with the program, it has a name, a password and a wallet. Also has a list of the tickets that were bougth by the user and a list of the subscriptions that the user has subscribed to.
# Attributes
- -String **name**: The user's name.
- -String **password**: The user's non-encrypted password.
- -int **wallet**: The user's actual money to spend on the program.
- -Ticket[] **ticketHistory**: The list that contains every ticket that the user has bougth.
- -Subscription[] **subscription**: The list of every user's subscription.
- +static final int **MAX_TICKETS**: The maximum amount of tickets that the user can buy.
- +static final int **MAX_SUBSCRIPTION**: The maximum amount of subscriptions that the user can get.
# Constructor
Creates a new user with the data given by the parameters, the lists are created taking into account the constants "MAX_TICKETS" for "ticketHistory" and "MAX_SUBSCRIPTION" for "subscription".
## Parameters
- String **name**: The user's name.
- String **password**: The user's non-encrypted password.
# Methods
## + void setWallet
Changes the user's money for the parameter's one.
- Parameters
  - int **wallet**: The new users's money.
## + void setTicket
Adds a new ticket to the list "ticketHistory".
- Parameters
  - Ticket **ticket**: The new ticket to be added in the list.
## + void setNewSubscription
Adds a new subscription to the list "subscription".
- Parameters
  - Subscription **subscription**: The new subscription to be added in the list.
## + String getName
Returns the user's name.
- return **name**: The user's name.
## + String getPassword
Returns the user's non-encrypted password.
- return **password**: The user's non-encrypted password.
## + int getWallet
Returns the user's current money.
- return **wallet**: The user's current money.
## + Ticket[] getTicketHistory
Returns the list "ticketHistory".
- return **ticketHistory**: The list that contains every ticket that the user has bougth.
## + Subscription[] getSubscription
Returns the list "subscription".
- return **subscription**: The list of every user's subscription.
## + void deleteSubscription
Deletes the subscription selected by the parameter.
- Parameters
  - int **subscriptionArrayNumber**: The number in the list "subscription" of the subscription that is going to be deleted.