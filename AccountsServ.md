This class is used to manage everything about the accounts.

## Constructor
This class is being used on a static way, so it uses the default constructor.

## Methods
### + static boolean isIdAvailable
Checks if an id is currently being used.
- Parameters
  - **String** id: The id to be checked.
- Returns: The boolean representing if the id is available.

### + Account searchAccount
Returns the account that has the id selected.
- Parameters
  - **String** : The coupon to be added.

### + void remove
Removes a coupon from the "coupons" list.
- Parameters
  - **Coupon** coupon: The coupon to be removed.

### + void remove
Removes a ticket from the "tickets" list.
- Parameters
  - **Ticket** ticket: The ticket to be removed.

### + void refresh
Refreshes the current availability status of the vehicle.

### - void changeCurrentCapacity
Adds the variation to the current capacity number.
- Parameters
  - **int** variation: The number to be added to the current capacity.

### + VType getType
Returns the vehicle's type.
- Returns: The vehicle's type.

### + Ticket[] getTickets
Returns a new array created from "tickets" array.
- Returns: A new array created from "tickets" array.

### + Ticket[] getCoupons
Returns a new array created from "coupons" array.
- Returns: A new array created from "coupons" array.

### + int[] getCapacity
Returns the "capacity" array.
- Returns: "capacity" array.

### + void setCapacity
Changes the "capacity" array for the parameter's one.
- Parameters
   - **int[]** capacity: The array which will replace "capacity".

### + Company getCompany
Returns the company that owns this vehicle.
- Returns: The company that owns this vehicle.

### + void setCompany
Changes the current company that owns this vehicle for the parameter's one.
- Parameters
  - **Company** company: The new company that will own the vehicle.

### + RouteSequence getRouteSeq
Returns the route sequence that this vehicle is following.
- Returns: The route sequence that this vehicle is following.

### + void setRouteSeq
Changes the current route sequence that this vehicle is following.
- Parameters
  - **RouteSequence** routeSeq: The new route sequence that will follow this vehicle.

### + boolean getAvailability
Returns the availability of the vehicle.
- Returns: Represents when the vehicle is available in this moment.

### + void setAvailability
Changes the availability for the parameter's one.
- Parameters
  - int **availability**: The new availability of the vehicle.

### + String getPlate
Returns the plate of the vehicle.
- Returns: The plate of the vehicle.

### + void setPlate
Changes the plate of the vehicle for a new one.
- Parameters
  - **String** plate: The new plate of the vehicle.

### + void getId
Returns the id of the vehicle (the plate).
- Returns: The id of the vehicle.

### + int getPrice
Returns the price of the ticket to travel on this vehicle.
- Returns: The price of the ticket to travel on this vehicle.

### + void setPrice
Changes the price to buy a ticket for this vehicle.
- Parameters
  - **int** price: The new price of the ticket for this vehicle.

### + int[] getRevenue
Returns the "revenue" array.
- Returns: The "revenue" array.

### + LocalDateTime getLastCheck
Returns the last time when the revenue of this vehicle was checked.
- Returns: The date when the revenue was checked.

### + void delete
Deletes this vehicle from the data base and its references from other objects.