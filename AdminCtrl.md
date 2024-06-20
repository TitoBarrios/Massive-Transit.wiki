This class is used to control anything about the admin and its interactions with the program.

## Attributes
- **Admin** admin: Current logged-in admin.

## Constructor
### AdminCtrl(Admin admin)
Creates a new admin controller with the data given by the parameters.
- Parameters
  - **Admin** admin: Current logged-in admin.

## Methods
### + User selectUser
Shows a menu to select an user using the array given in the parameters.
- Parameters:
  - **User[]** users: The users that are able to be selected.
- Returns: The user selected by the admin.

### + String userAdminInfo
Returns the information that the administrator needs of an user.
- Parameters:
  - **User** user: The user to build the information.
- Returns: The user's information.

### + Company selectCompany
Shows a menu to select a company using the array given in the parameters.
- Parameters:
  - **Company[]** companies: The companies that are able to be selected.
- Returns: The company selected by the admin.

### + String companyAdminInfo
Returns the information that the administrator needs of a company.
- Parameters:
  - **Company** company: The company to build the information.
- Returns: The company's information.

### + RouteSequence selectRouteSequence
Shows a menu to select a route sequence using the array given in the parameters.
- Parameters:
  - **RouteSequence[]** routeSeqs: The users that are able to be selected.
- Returns: The route sequence selected by the admin.

### + String routeSeqAdminInfo
Returns the information that the administrator needs of a route sequence.
- Parameters:
  - **RouteSequence** routeSeq: The route sequence to build the information.
- Returns: The route sequence's information.

### + Vehicle selectVehicle
Shows a menu to select a vehicle using the array given in the parameters.
- Parameters:
  - **Vehicle[]** vehicles: The vehicles that are able to be selected.
- Returns: The vehicle selected by the admin.

### + String vehicleAdminInfo
Returns the information that the administrator needs of a vehicle.
- Parameters:
  - **Vehicle** vehicle: The vehicle to build the information.
- Returns: The vehicle's information.

### + Coupon selectCoupon
Shows a menu to select a coupon using the array given in the parameters.
- Parameters:
  - **Coupon[]** coupons: The coupons that are able to be selected.
- Returns: The vehicle selected by the admin.

### + String couponAdminInfo
Returns the information that the administrator needs of a coupon.
- Parameters:
  - **Coupon** coupon: The coupon to build the information.
- Returns: The vehicle's information.