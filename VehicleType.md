This enum represents the type of vehicle that can be airplane, bus, ship and travel bus. Each type of vehicle has a name, a plural name, a name with upper case in the first letter and a integer number.
# Attributes
- -String **name**: The name of the type of vehicle.
- -String **pluralName**: The name in plural of the type of vehicle.
- -String **upperCaseName**: The name with upper case in the first letter.
- -int **value**: The integer associated value.
# Constructor
- String **name**: The name of the type of vehicle.
- String **pluralName**: The name in plural of the type of vehicle.
- String **upperCaseName**: The name with upper case in the first letter.
- int **value**: The integer associated value.
# Enum
- **AIRPLANE**: First type of vehicle, associated number 0.
- **BUS**: Second type of vehicle, associated number 1.
- **SHIP**: Third type of vehicle, associated number 2.
- **TRAVEL_BUS**: Fourth and last type of vehicle, associated number 3.
# Methods
## + static VehicleType createByInteger
Return the vehicle type enum associated with the number in the paremeter.
- Parameters
  - int **value**: Number which will be compared to return the enum associated.
- return **VehicleType**: Vehicle type associated with the number, default BUS.
## + String getName
Returns the name of the enum.
- return **name**: The name of the type of vehicle.
## + String getPluralName
Returns the plural name of the enum.
- return **pluralName**: The plural name of the type of vehicle.
## + String getUpperCaseName
Returns the upper case name of the enum.
- return **upperCaseName**: The name of the type of vehicle with upper case in the first letter.
## + int getValue
Returns the integer associated with the enum.
- return **value**: The integer associated with the type of vehicle.