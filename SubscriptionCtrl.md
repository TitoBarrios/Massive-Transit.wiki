This class is used to control anything about the user subscriptions.

## Attributes
- **User** user: Current logged-in user.

## Constructor
### SubscriptionCtrl(User user)
Creates a new subscription controller with the data given by the parameters.
- Parameters
  - **User** user: Current logged-in user.

## Methods
### + Subscription selectSubscription
Shows a menu to select a subscription using the active subscriptions.
- Returns: The subscription selected by the user.

### + VType selectType
Returns the vehicle type selected by the user.
- Returns: The vehicle type selected by the user.

### + DayOfWeek selectPaymentDay
Returns the day of the week when the ticket will be automatically bought and active.
- Returns: The day of week when the ticket will be bought.

### + RouteSequence selectRouteSeq
Shows a menu to select a route sequence from the filtered ones.
- Parameters
  - **VType** type: The type of route sequence.
  - **DayOfWeek** paymentDay: The day when the route sequence should be active.
- Returns: The selected route sequence.

### + String selectRoute
Shows a menu to select a route from the route sequence of the parameter.
- Parameters
  - **RouteSequence** routeSeq: The route sequence where the route will be selected.
- Returns: The route selected by the user.

### + Coupon.AppliesTo selectApplicable
Shows a menu to select the applicable object for the coupon.
- Returns: The applicable object for the coupon.

### + Vehicle[] selectVehicles
Shows a menu to create an array of selected vehicles from the owned ones by the company.
- Returns: The array of selected vehicles.

### + RouteSequence[] selectRouteSeqs
Shows a menu to create an array of selected route sequences from the owned ones by the company.
- Returns: The array of selected route sequences.

### + Route[] selectRoutes
Shows a menu to create an array of selected routes from the route sequence selected.
- Returns: The array of selected routes.

### - RouteSequence selectRouteSeq
Shows a menu to select a route sequence using the company route sequences.
- Returns: The route sequence selected by the company.

### - <T\> void addUntilStop
Creates the menu to add elements from a list until the company selects the stop option and then.
- Parameters
  - **ArrayList<T\>** arrayList: The list where the elements will be added.
  - **T[]** list: The list of the objects to be added.
 
### - boolean isRepeated
Checks if a number is included in an array list.
- Parameters
  - **ArrayList<Integer/>** selected: The list of numbers to be compared.
  - **int** selection: The number selected.
 
### + Coupon.DiscountType selectDiscountType
Shows a menu to select the discount type of the coupon.
- Returns: The discount type of the coupon.

### - int selectDiscount
Shows a menu to select the discount of the coupon.
- Returns: The discount of the coupon.

### - int selectRouteSeq
Shows a menu to select a route sequence using the company route sequences.
- Returns: The discount of the coupon.

### - LocalDateTime selectDate
Shows a menu to select a date with a specific format.
- Returns: The date selected.

### - DayOfWeek[] selectActiveDays
Shows a menu to select the days when the coupon will be active.
- Returns: The days when the coupon will be active.