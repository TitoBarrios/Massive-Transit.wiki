This class represents the object "Ticket" which is the object that the user is going to buy to travel. It has a name, an owner, a vehicle and availability. Also has a list of dates and a list of the number of the routes in the vehicle's "routes" list.
# Attributes
- -String **name**: The name of the ticket, it is automatically created.
- -User **owner**: The user that bought the ticket.
- -LocalDateTime[] **dates**: List of starting and expiration date of the ticket.
- -Vehicle **vehicle**: The vehicle where the owner is going to use this ticket.
- -int[] **routesNumber**: List of entry and exit numbers of routes in the routes list of the vehicle.
- -boolean **availability**: Current ticket availability (working, expired).
- +static final int **MAX_DATES**: Maximum number of dates in the list "dates".
- +static final int **MAX_ROUTES_NUMBER**: Maximum number of routes int the list "routesNumber".
# Constructor
Creates a new ticket with the data given by the parameters, the lists are created taking into account the constants "MAX_DATES" for "dates" and "MAX_ROUTES_NUMBER" for "routesNumber".
- Parameters
  - User **owner**: The user that bought the ticket.
  - Vehicle **vehicle**: The vehicle where the user is going to use this ticket.
  - LocalDateTime **startingDate**: The date when the ticket is going to be used, the first object in the list "dates".
  - LocalDateTime **expirationDate**: The date when the ticket expires, the second and last object in the list "dates".
  - int **routeEntry**: The number of the route where the user is going to enter in the vehicle in the list "routes" of the vehicle, the first object in the list "routesNumber".
  - int **routeExit**: The number of the route where the user is going to leave the vehicle in the list "routes" of the vehicle, the second and last object in the list "routesNumber".
# Methods
## + void setName
Changes the name of the ticket.
- Parameters
  - String **name**: The new name of the ticket.
## + void setAvailability
Changes the availability of the ticket (working, expired).
- Parameters
  - boolean **availability**: The new availability state of the ticket.
## + String getname
Returns the ticket's name.
- return **name**: The name of the ticket.
## + User getOwner
Returns the user that bought the ticket.
- return **owner**: The user that bougth the ticket.
## + LocalDateTime[] getDates
Returns the list of dates when the ticket is going to be used and expire.
- return **dates**: List of starting and expiration date of the ticket.
## + Vehicle getVehicle
Returns the vehicle where the ticket is going to be used.
- return **vehicle**: The vehicle where the wicket is going to be used.
## + int[] getRoutesNumber
Returns the list of entry and exit numbers of routes in the routes list of the vehicle.
- return **routesNumber**: The list of entry and exit numbers of routes in the routes list of the vehicle.
## + boolean getAvailability
Returns the current availability of the ticket.
- return **availability**: Current ticket availability (working, expired).