This class manages the data base of the program.

## Attributes
- static **Admin** admin: The current admin.
- static **List<Account\>** accounts: The created accounts list (users and companies).
- static **List<RouteSequence\>** routeSeqs: The created route sequences list.
- static **List<Vehicle\>** vehicles: The created vehicles list.
- static **List<Coupon\>** coupons: The created coupons list.

## Constructor
This class is used on a static way so it doesn't need constructor.

## Methods
### + static void initialize
This method initializes the class "DB" so it can be used correctly.

### + static void store
Adds an account object to the "accounts" list.
- Parameters
  - **Account** account: The account to be added.

### + static void store
Adds a route sequence object to the "routeSeqs" list.
- Parameters
  - **RouteSequence** routeSeq: The route sequence to be added.

### + static void store
Adds a vehicle object to the "vehicles" list.
- Parameters
  - **Vehicle** vehicle: The vehicle to be added.

### + static void store
Adds a coupon object to the "coupons" list.
- Parameters
  - **Coupon** coupon: The coupon to be added.

### + static void remove
Removes the account given in the parameters from the "accounts" list.
- Parameters
  - **Account** account: The account to be removed.

### + static void remove
Removes the route sequence given in the parameters from the "routeSeqs" list.
- Parameters
  - **RouteSequence** routeSeq: The route sequence to be removed.

### + static void remove
Removes the vehicle given in the parameters from the "vehicles" list.
- Parameters
  - **Vehicle** vehicle: The vehicle to be removed.

### + static void remove
Removes the coupon given in the parameters from the "coupons" list.
- Parameters
  - **Coupon** coupon: The coupon to be removed.

### + static Admin getAdmin
Returns the current admin.
- Returns: The current admin.

### + static Account[] getAccounts
Returns a new array created from "accounts" array.
- Returns: A new array created from "accounts" array.

### + static RouteSequence[] getAdmins
Returns a new array created from "routeSeqs" array.
- Returns: A new array created from "admin" array.

### + static Vehicle[] getVehicles
Returns a new array created from "vehicles" array.
- Returns: A new array created from "vehicles" array.

### + static Admin[] getAdmins
Returns a new array created from "admins" array.
- Returns: A new array created from "admin" array.

### + static Coupons[] getCoupons
Returns a new array created from "coupons" array.
- Returns: A new array created from "coupons" array.

### + static void setAdmin
Changes the current admin for a new one.
- Parameters
  - **Admin** admin: The new admin.