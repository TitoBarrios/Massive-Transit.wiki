This class is used to manage the route sequences in the program.

## Constructor
This class is being used on a static way, so it uses the default constructor.

## Methods
### + static RouteSequence[] filterByLaboralDay
Returns an array of the filtered route sequences by a day of week.
- Parameters
  - **DayOfWeek** laboralDay: The laboral day to filter the route sequences.
  - **RouteSequence[]** routeSeqs: The route sequences to be filtered.
- Returns: The list of the filtered route sequences by laboral day.

### + static RouteSequence[] filterByType
Returns an array of the filtered route sequences by the vehicle type.
- Parameters
  - **VType** filter: The type of vehicle the route sequence manage to filter.
  - **RouteSequence[]** routeSeqs: The route sequences to be filtered.
- Returns: The list of the filtered route sequences by the vehicle type.

### + static RouteSequence[] filterByAvailability
Returns an array of the filtered route sequences by availability.
- Parameters
  - **boolean** isAvailable: The availability status to filter the route sequences.
  - **RouteSequence[]** routeSeqs: The route sequences to be filtered.
- Returns: The list of the filtered route sequences by availability.