This abstract class represents an "Account" which is an object that can interact with the program.

## Attributes
  - **String** id: The account's id.
  - **String** password: The user's encrypted password.

## Constructor
### Account(String id, String password)
Creates a new account with the data given by the parameters and stores this object in the data base.
- Parameters
  - **String** id: The user's name.
  - **String** password: The user's encrypted password.

## Methods
### + String getId
Returns the account's id.
- Returns: The account's id.

### + void setId
Changes the account's id.
- Parameters
  - **String** id: The new id.

### + String getPassword
Returns the account's encrypted password.
- Returns: The account's encrypted password.

### + void setPassword
Encrypts and changes the current password.
- Parameters
  - **String** password: The new password to be encrypted.

### + void delete
Removes this account from the data base.