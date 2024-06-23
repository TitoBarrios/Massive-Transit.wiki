This class is used to control anything about the company vehicle.

## Attributes
- **Company** company: Current logged-in company.

## Constructor
### VehicleCtrl(Company company)
Creates a new vehicle controller with the data given by the parameters.
- Parameters
  - **Company** company: Current logged-in company.

## Methods
### + Vehicle selectVehicle
Shows a menu to select a vehicle using the parameter's list.
- Parameters
  - **Vehicle[]** vehicles: The vehicles selectable list.
- Returns: The vehicle selected by the company.

### + VType selectType
Show a menu to select a type of vehicle.
- Returns: The type of vehicle selected.

### + String selectPlate
Returns the plate wrote by the company.
- Returns: The plate wrote by the company.

### + int selectCapacity
Shows a menu to write the capacity of a vehicle.
- Returns: The capacity selected.

### + RouteSequence selectRouteSeq
Shows a menu to select a route sequence from a list.
- Parameters
  - **RouteSequence[]** routeSeq: The selectable route sequences list.
- Returns: The route sequence selected.