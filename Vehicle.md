This class represents an object "Vehicle" that can transport passengers and has a plate, a type, a company, a price, capacity and an availability. Also has a list of routes and the tickets created for this object.
This is the parent class of model.Airplane, model.Bus, model.Ship and model.TravelBus.
# Atributtes
- -String **plate**: The plate of the vehicle.
- -VehicleType **vehicleType**: The type of vehicle (airplane, bus, ship, travel bus).
- -String **company**: The company that owns this vehicle.
- -Route[] **routes**: The list of routes that this vehicle can travel.
- -Ticket[] **tickets**: The list of tickets sold by this vehicle.
- -int **price**: The price of the ticket to travel on this vehicle.
- -int **capacity**: The maximum amount of people that can travel on this vehicle at the same time.
- -int **currentCapacity**: The amount of people that are travelling on this vehicle at the moment.
- -boolean **availability**: Represents when the vehicle is available in this moment.
- -final static int **MAX_TICKETS**: The maximum amount of tickets that this vehicle can sell.
- -final static int **MAX_ROUTES**: The maximum amount of routes that this vehicle can travel.

# Constructor
Creates a new vehicle with the data given by the parameters, the lists are created taking into account the constants "MAX_TICKETS" for "tickets" and "MAX-ROUTES for "routes".
## Parameters
- -String **plate**: The plate of the vehicle.
- -VehicleType **vehicleType**: The type of vehicle (airplane, bus, ship, travel bus).
- -String **company**: The company that owns this vehicle.
- -Route[] **routes**: The list of routes that this vehicle can travel.
- -int **price**: The price of the ticket to travel on this vehicle.
- -int **capacity**: The maximum amount of people that can travel on this vehicle at the same time.
- -int **currentCapacity**: The amount of people that are travelling on this vehicle.
# Methods
## + void deleteTicket
Deletes the ticket selected by the parameter.
- Parameters
  - int **ticketPosition**: The position in the list "tickets" of the ticket that is going to be deleted.
## + void setCompany
Changes the company for the parameter's one.
- Parameters
  - String **company**: The new company of the vehicle.
## + void setRoutes
Changes the routes list for the parameter's one.
- Parameters
  - Route[] **routes**: The new routes list of the vehicle.
## + void setTicket
Adds one ticket to the "tickets" list.
- Parameters
  - Ticket **ticket**: The new ticket to be added.
## + void setCurrentCapacity
Changes the current capacity for the parameter's one.
- Parameters
  - int **currentCapacity**: The new current capacity of the vehicle.
## + void setAvailability
Changes the availability for the parameter's one.
- Parameters
  - int **availability**: The new availability of the vehicle.
## + String getPlate
Returns the plate of the vehicle.
- return
**plate**: The plate of the vehicle.
## + VehicleType getVehicleType
Returns the type of the vehicle.
- return
**vehicleType**: he type of vehicle (airplane, bus, ship, travel bus).
## + String getCompany
Returns the company of the vehicle
- return
**company**: The company that owns this vehicle.
## + Route[] getRoutes
Returns the list of routes of the vehicle.
- return
**routes**: The list of routes that this vehicle can travel.
## + Ticket[] getTickets
Returns the list of tickets that were sold by this vehicle.
- return
**tickets**: The list of tickets sold by this vehicle.
## + int getPrice
Returns the price of the ticket to travel on this vehicle.
- reutrn
**price**: The price of the ticket to travel on this vehicle.
## + int getCapacity
Returns the maximum capacity of people that can travel at the same time on this vehicle.
- return
**capacity**:The maximum amount of people that can travel on this vehicle at the same time.
## + int getCurrentCapacity
Returns the current amount of people travelling in this vehicle at the moment.
- return
**currentCapacity**: The amount of people that are travelling on this vehicle at the moment.
## + boolean getAvailability
Returns the availability of the vehicle.
- return
**availability**: Represents when the vehicle is available in this moment.