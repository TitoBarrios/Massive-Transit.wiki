This is the background data base class, here, anything can be deleted and everything is saved.

## Attributes
- static **ArrayList<Admin\>** admins: The created administrators list.
- static **ArrayList<Account\>** accounts: The created accounts list (users and companies).
- static **ArrayList<RouteSequence\>** routeSeqs: The created route sequences list.
- static **ArrayList<Vehicle\>** vehicles: The created vehicles list.
- static **ArrayList<Coupon\>** coupons: The created coupons list.

## Constructor
This class is used on a static way so it doesn't need constructor.

## Methods
### + static void initialize
This method initializes the class archive so it can be used correctly. 
- Parameters
  - **Vehicle[]** vehicles: The vehicles selectable list.
- Returns: The vehicle selected by the company.

### + static void store
Adds an admin object to the "admins" list.
- Parameters
  - **Admin** admin: The admin to be added.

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

### + static Admin[] getAdmins
Returns a new array created from "admins" array.
- Returns: A new array created from "admin" array.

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