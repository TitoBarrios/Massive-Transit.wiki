This class is used to control anything about the user tickets.

## Attributes
- **User** user: Current logged-in user.

## Constructor
### TicketCtrl(User user)
Creates a new ticket controller with the data given by the parameters.
- Parameters
  - **User** user: Current logged-in user.

## Methods
### + VType selectType
Shows a menu to select a vehicle type for the route sequence.
- Returns: The vehicle type selected by the user.

### + Route selectRoute
Shows a menu to select a route sequence from the filtered list.
- Parameters
  - **Route[]** routes: The list of selectable routes.
  - **String** message: The message to show to the user to select a route.
- Returns: The route selected.

### + String selectVehicle
Show a menu to select a vehicle from a list.
- Parameters
  - **Vehicle[]** vehicles: The list of selectable vehicles.
  - **Coupon[]** applicable: The list of applicable coupons,
- Returns: The selected vehicle.

### + Coupon selectCoupon
Shows a menu to select a coupon from a list.
- Parameters
  - **Coupon[]** coupons: The list of selectable coupons.
  - **int** price: The price of the ticket (used to compare the coupons).
- Returns: The selected coupon.