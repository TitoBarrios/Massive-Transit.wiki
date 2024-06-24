This class is being used to manage the wallet in the program.

## Constructor
This class is used on a static way, so it has the default constructor.

## Methods
### + static void addFunds
Adds funds to an user wallet.
- Parameters
  - **User** user: The user who will get the funds.
  - **int** funds: The funds to be added.

### + static void charge
Charges an user a certain price, if it fails, it may throw a "NotAffordableException".
- Parameters
  - **User** user: The user who will be charged.
  - **int** price: The price.

### + static void isAffordable
Checks if an user has enough money to pay a certain price.
- Parameters
  - **User** user: The user who will be checked.
  - **int** price: The quantity to be checked.
- Returns: If the user is able to pay the price.