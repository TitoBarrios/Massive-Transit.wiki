
This class is used to control anything about the admin and its interactions with the program.

## Attributes
- **Company** company: Current logged-in company.

## Constructor
### CouponCtrl(Company company)
Creates a new coupon controller with the data given by the parameters.
- Parameters
  - **Company** company: Current logged-in company.

## Methods
### + Coupon selectCoupon
Shows a menu to select a coupon using the company coupons.
- Returns: The coupon selected by the company.

### + String selectName
Returns the name wrote by the company.
- Returns: The name wrote by the company.

### + String selectString
Returns the text wrote by the company.
- Returns: The text wrote by the company.

### + Coupon.Type selectType
Shows a menu to select the coupon's type.
- Returns: The selected type.

### + String selectRedeemWord
Shows a menu to select the redeeming word of the company.
- Returns: The redeem word selected by the admin.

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