This class is used to control anything about the route sequences managed by the companies.

## Attributes
- **Company** company: Current logged-in company.

## Constructor
### RouteSeqCtrl(Company company)
Creates a new route sequence controller with the data given by the parameters.
- Parameters
  - **Company** company: Current logged-in company.

## Methods
### + RouteSequence selectRouteSeq
Shows a menu to select a route sequence using the parameter's list.
- Parameters
  - **RouteSequence[] routeSeqs**: The selectable route sequences list.
- Returns: The route sequence selected by the company.

### + VType selecType
Shows a menu to select a route sequence using the parameter's list.
- Parameters
  - **RouteSequence[] routeSeqs**: The selectable route sequences list.
- Returns: The route sequence selected by the company.

### + String selectId
Show a menu to return the route sequence name wrote by the company.
- Returns: The route sequence name wrote by the company.

### + DayOfWeek[] selectLaboralDays
Shows a menu to select the days of the week when the route sequence will be active.
- Returns: The list of days of the week when the route sequence will be active.

### + LocalTime selectStartingTime
Shows a menu to select the time when a route will start.
- Returns: The time when a route will start.

### + int selectStopsQuantity
Shows a menu to select the number of stops that a route sequence will have.
- Returns: The number of stops that a route sequence will have.

### + int[] selectIntervals
Shows a menu to wirte the amount of minutes that a vehicle lasts from one stop to the next one.
- Parameters
  - **int** stops: The amount of stops.
- Returns: The list of intervals in minutes.