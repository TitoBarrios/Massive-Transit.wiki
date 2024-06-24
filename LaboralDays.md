This class is being used to manage the laboral days in the program.

## Constructor
This class is used on a static way, so it has the default constructor.

## Methods
### + static LocalDateTime adjustTime
Changes the date of a "LocalDateTime" variable to adjust it for the laboral days.
- Parameters
  - **DayOfWeek[]** laboralDays: The laboral days to adjust the date.
  - **LocalDateTime** time: The date to be changed.

### + static DayOfWeek[] fromInt
Converts an array of number into an array of days of week.
- Parameters
  - **int[]** numbers: The numbers to be converted.
- Returns: The day of week array converted from the numbers.

### + static DayOfWeek fromInt
Converts a number into a day of week variable.
- Parameters
  - **int** number: The number to be converted.
- Returns: The day of week array converted from the number.

### + static boolean isDayForWork
Checks if the current day is a laboral day using the laboral days array in the parameters.
- Parameters
  - **DayOfWeek[]** laboralDays: The list of laboral days.
- Returns: If the current day is a laboral day.