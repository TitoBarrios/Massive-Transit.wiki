This class represents a data base that stores information about vehicles, routes and users, also stores the current date information. 
# Attributes
- -LocalDateTime **currentDate**: The current date information to make some comparations and calculations.
- -Bus[] **buses**: The buses list of the data center.
- -Airplane[] **airplanes**: The airplanes list of the data center.
- -Ship[] **ships**: The ships list of the data center.
- -TravelBus[] **travelBuses**: The travel buses list of the data center.
- -Route[][] **routes**: The routes matrix of the data center.
- -User[] **user**: The users list of the data center.
- +static final int **MAX_BUSES**: Maximum quantity of buses that can store the data center.
- +static final int **MAX_AIRPLANES**: Maximum quantity of airplanes that can store the data center.
- +static final int **MAX_SHIPS**: Maximum quantity of ships that can store the data center.
- +static final int **MAX_TRAVEL_BUSES**: Maximum quantity of travel buses that can store the data center.
- +static final int **MAX_ROUTES**: Maximum quantity of columns of the matrix "routes" that can store the data center.
- +static final int **MAX_USERS**: Maximum quantity of users that can store the data center.

# Constructor
The constructor creates a new data center, initialize "currentDate" and creates the lists of every object that is stored taking into account the constants.  
No parameters.
# Methods
## + void setBuses
Changes the buses list of the data center to the paramether's list.
- Parameters
  - Bus[] **buses**: The new buses list.
## + void setAirplanes
Changes the airplanes list of the data center to the paramether's list.
- Parameters
  - Airplane[] **airplanes**: The new airplanes list.
## + void setShips
Changes the ships list of the data center to the paramether's list.
- Parameters
  - Ship[] **ships**: The new ships list.
## + void setTravelBuses
Changes the travel buses list of the data center to the paramether's list.
- Parameters
  - TravelBus[] **travelBuses**: The new travel buses list.
## + LocalDateTime getCurrentDate
Returns the current date information.
- return **currentDate**: The current date information (year, month, day, day of week, hour, minute)
## + Airplane[] getAirplanes
Returns the airplanes list stored in the data center.
- return **airplanes**: The list of airplanes stored in the data center.
## + Bus[] getBuses
Returns the buses list stored in the data center.
- return **buses**: The list of buses stored in the data center.
## + Ship[] getShips
Returns the ships list stored in the data center.
- return **ships**: The list of ships stored in the data center.
## + TravelBus[] getTravelBuses
Returns the travel buses list stored in the data center.
- return **travelBuses**: The list of travel buses stored in the data center.
## + Route[][] getRoutes
Returns the routes matriz stored in the data center.
- return **routes**: The matriz of routes stored in the data center.
## + User[] getUsers
Returns the users list stored in the data center.
- return **users**: The list of users stored in the data center.