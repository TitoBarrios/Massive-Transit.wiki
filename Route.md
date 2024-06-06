This class represents an object "Route" that tells another objects where to go and how many time does the trip takes.

## Attributes
- **LocalDateTime[]** stops: This list has the dates when the route starts and finishes.
- **String[]** stopsName: The name of each stop.
- **ArrayList<Coupon>** coupons: The coupons available for this route.
- **String** name: The name of the route, shows where starts and where ends.
- **boolean** isAvailable: Is the route available?

## Enums
- **StopType**
  - ENTRY
  - EXIT

## Constructor
### Route(Route route)
Creates a copy of the given route.
- Parameters
  - **Route** route: The route to be copied.

### Route(String name, LocalDateTime[] stops, String[] stopsName)
Creates a new route with the data given by the parameters and checks its availability.
- Parameters
  - **String** name: The name of the route.
  - **LocalDateTime[]** stops: The date when the route starts and finishes.
  - **String[]** stopsName: The name of each stop.

## Methods
### + void add
Adds a new coupon to the array list "coupons".
- Parameters
  - **Coupon** coupon: The coupon to be added to the list.

### + void checkAvailability
Checks the availability of the route taking into account the current date and the stops.

### + void remove
Remove the coupon given in the parameters of the list "coupons".
- Parameters
  - **Coupon** coupon: The coupon to be removed.

### + LocalDateTime[] getStops
Returns the list "stops".
- Returns: The list "stops".

### + void setStops
Replaces the current list "stops" with the given list.
- Parameters
  - **LocalDateTime[]** stops: The new list.

### + Coupon[] getCoupons
Returns a new list created from the array list "coupons".
- Returns: A list of coupons from the array list "coupons".

### + String getName
Returns the name of the route.
- Returns: The name of the route.

### + void setName
Changes the name of the route.
- Parameters
  - **String** name: The new name of the route.

### + boolean getIsAvailable
Returns the current availability state of the route.
- Returns: Is the route available?

### + void setIsAvailable
Changes the availability state of the route.
- Parameters
  - **boolean** isAvailable: The new boolean.

### + String info
Creates a string with all the information needed to know the route.
- Returns: The string with the route's details.