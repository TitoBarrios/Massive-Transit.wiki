This class represents an object "Subscription" that charge the user and creates automatically the ticket that the user is subscribed for. It has a day of the week, the type of the vehicle, the number of the vehicle on the datacenter's list and the number on the vehicle "routes" list of the entry and exit route to create the ticket.
# Attributes
- -DayOfWeek **dayOfWeek**: The day of the week that this subscription will buy the ticket automatically.
- -VechicleType **vehicleType**: The type of vehicle to buy the ticket for.
- -int **vehicleArrayNumber**: The number of the vehicle in the data center list.
- -int **routeEntryArrayNumber**: The number of the route where the user is going to enter to the vehicle.
- -int **routeExitArrayNumber**: The number of the route where the user is going to leave the vehicle
# Constructor
Creates a new subscription with the data given by the parameters.
- Parameters
  - DayOfWeek **dayOfWeek**: The day of the week that this subscription will buy the ticket automatically.
  - VechicleType **vehicleType**: The type of vehicle to buy the ticket for.
  - int **vehicleArrayNumber**: The number of the vehicle in the data center list.
  - int **routeEntryArrayNumber**: The number of the route where the user is going to enter to the vehicle.
  - int **routeExitArrayNumber**: The number of the route where the user is going to leave the vehicle
# Methods
## + DayOfWeek getDayOfWeek
Returns the day of week that the subscription is using to create the tickets.
- return **dayOFWeek**: The day of the week that this subscription will buy the ticket automatically.
## + VehicleType getVehicleType
Returns the type of vehicle that the subscription is using to buy the ticket.
- return **vehicleType**: The type of vehicle to buy the ticket for.
## + int getVehicleArrayNumber
Returns the number of the vehicle in the data center list.
- return **vehicleArrayNumber**: The number of the vehicle in the data center list.
## + int getRouteEntryArrayNumber
Returns the number of the route where the user is going to enter the vehicle in the list "routes" of the vehicle.
- return **routeEntryArrayNumber**: The number of the route where the user is going to enter to the vehicle.
## + int getRouteExitArrayNumber
Returns the number of the route where the user is going to leave the vehicle in the list "routes" of the vehicle.
- return **routeExitArrayNumber**: The number of the route where the user is going to leave the vehicle