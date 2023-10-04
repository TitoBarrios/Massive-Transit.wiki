This class represents an object "Route" that tells another objects where to go and how many time does the trip takes. It has a name and availability state. Also has a list of stops created for this object.
# Attributes
- -String **name**: The name of the route, shows where starts and where ends.
- -LocalDateTime[] **stops**: The list of stops, has the date when the route starts and when the route ends.
- -boolean **availability**: The current availability state of the route (unavailable, available).
- +static final int **MAX_STOPS**: The maximum number of stops that the routes can have.
# Constructor
Creates a new route with the data given by the parameters, the lists are created taking into account the constants "MAX_STOPS" for "stops".
- Parameters
  - String **name**: The name of the route.
  - LocalDateTime[] **stops**: The date when the route starts and when the route ends.
# Methods
## + void setName
Changes the name of the route.
- Parameters
  - String **name**: The new name of the route.
## + void setAvailability
Changes the availability state of the route (unavailable, available).
- Parameters
  - boolean **availability**: The new availability state of the route.
## + String getName
Returns the name of the route.
- return **name**: The name of the route.
## + LocalDateTime[] getStops
Returns the list of dates when the route is going to start and finish.
- return **stops**: The list of stops, has the date when the route starts and when the route ends.
## + LocalDateTime getStop
Returns the stop selected by the parameter.
- Parameters
  - int **number**: The number of the stop in the list "stops" of the route.
- return **stop**: A LocalDateTime object, it is the stop that was selected by the number in the parameter.
## + boolean getAvailability
Returns the current availability state of the route (unavailable, available).
- return **availability**: The current availability state of the route (unavailable, available).