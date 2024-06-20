This enum represents the type of vehicle that can be airplane, bus, ship and travel bus. Each type of vehicle has a name, a plural name and a name with upper case in the first letter.

## Attributes
- **String** name: The name of the type of vehicle.
- **String** pluralName: The name in plural of the type of vehicle.
- **String** upperCaseName: The name with upper case in the first letter.

## Constructor
- **String** name: The name of the type of vehicle.
- **String** pluralName: The name in plural of the type of vehicle.
- **String** upperCaseName: The name with upper case in the first letter.

## Enum
- **AIRPLANE**: First type of vehicle.
- **BUS**: Second type of vehicle.
- **SHIP**: Third type of vehicle.
- **TRAVEL_BUS**: Fourth and last type of vehicle.

## Methods
### + String getName
Returns the name of the enum.
- Returns: The name of the type of vehicle.

### + String getPluralName
Returns the plural name of the enum.
- Returns: The plural name of the type of vehicle.

### + String getUpperCaseName
Returns the upper case name of the enum.
- Returns: The name of 
the type of vehicle with upper case in the first letter.

### + static String menu
Returns the message to show to create a menu based on the vehicle's type.
- Returns: The menu message.