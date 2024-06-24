This class is being used to manage the log in services.

## Constructor
This class is used on a static way, so it has the default constructor.

## Methods
### + static boolean logIn
Used to log in an account, if it fails, may throw an "ElementNotFoundException" or an "InvalidCredentialsException".
- Parameters
  - **String** id: The account id.
  - **String** password: The account encrypted password.
- Returns: The log in confirmation status.

### + static Admin admin
This method is used for the log in service for the admin, if it fails, may throw an "InvalidCredentialsException".
- Parameters
  - **String** id: The admin id.
  - **String** password: The admin encrypted password.
- Returns: The log in confirmation status.