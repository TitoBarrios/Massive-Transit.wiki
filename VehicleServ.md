This class is used to manage the vehicles in the program.

## Constructor
This class is being used on a static way, so it uses the default constructor.

## Methods
### + static void checkVehiclesAvailability
Checks the availability of every vehicle of the list.
- Parameters
  - **Vehicle[]** vehicles: The vehicles to be checked.

### + static void createVehicle
Creates a new vehicle based on its type and the parameters.
- Parameters
  - **VType** type: The type of vehicle to be created.
  - **Company** company: The company that owns the new vehicle.
  - **String** plate: The plate of the new vehicle.
  - **RouteSequence** routeSeq: The route sequence that will follow the new vehicle.
  - **int** price: The price of the ticket of the new vehicle.
  - **int** capacity: The maximum capacity of the new vehicle.

### + static Vehicle[] filterByType
Returns the list of vehicles filtered by type.
- Parameters
  - **VType** type: The vehicle type to filter.
  - **Vehicle[]** vehicles: The vehicles to be filtered.
- Returns: The filtered list of vehicles.

### + static Vehicle findBestVehicle
Returns the best vehicle following the algorithm, it takes into account its price and capacity.
- Parameters
  - **Vehicle[]** vehicles: The vehicles to be compared.
- Returns: The best vehicle.

### + static Vehicle[] searchAvailableVehicles
Returns the list of vehicles filtered by availability.
- Parameters
  - **Vehicle[]** vehicles: The vehicles to be filtered.
- Returns: The available vehicles.

### + static Vehicle emptiestVehicle
Compares two vehicles and finds which is the emptiest taking into account its maximum capacity and its current passengers.
- Parameters
  - **Vehicle** vehicle1: The first vehicle to be compared.
  - **Vehicle** vehicle1: The second vehicle to be compared.
- Returns: The emptiest vehicle.