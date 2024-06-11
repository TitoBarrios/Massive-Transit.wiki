This class represents the object "Ticket" which is the object that the user is going to use to travel. 

## Attributes
- **User** buyer: The user that bought the ticket.
- **User** owner: The user that owns the ticket.
- **Vehicle** vehicle: The vehicle where the owner is going to use this ticket.
- **Routes[]** routes: List of entry and exit routes.
- **Coupon** coupon: The coupon used to buy this ticket.
- **String** name: The name of the ticket, it is automatically created.
- **int[]** price: The paid and real price.
- **boolean** isAvailable: Current ticket availability.
- **Subscription** subscription: If the ticket was bought by a subscription, this object will contain that subscription.

## Enums
- **PriceType**
  - PAID
  - REAL

## Constructor
### Ticket(User owner, User buyer, Coupon coupon, Vehicle vehicle, Route[] routes)
Creates a new ticket with the data given by the parameters, initializes the required variables and refreshes the availability status.
- Parameters
  - **User** owner: The user that owns the ticket.
  - **User** buyer: The user that bought the ticket.
  - **Coupon** coupon: The coupon used to buy this ticket.
  - **Vehicle** vehicle: The vehicle where the user is going to use this ticket.
  - **Routes[]** routes: List of entry and exit routes.

### Ticket(User owner, User buyer, Coupon coupon, Vehicle vehicle, Route[] routes)
Creates a new ticket with the data given by the parameters, initializes the required variables and refreshes the availability status.
- Parameters
  - **User** owner: The user that owns the ticket.
  - **User** buyer: The user that bought the ticket.
  - **Coupon** coupon: The coupon used to buy this ticket.
  - **Vehicle** vehicle: The vehicle where the user is going to use this ticket.
  - **Routes[]** routes: List of entry and exit routes.
  - **Subscription** subscription: If the ticket was bought by a subscription, this object will contain that subscription.

## Methods
### - void initialize
Initializes all the variables required such as: entry, name, price. Then, adds the current ticket to tickets list of the relevant objects.

### + void refresh
Changes the current availability status according to the entry and exit dates.

### + User getBuyer
Returns the user that bought the ticket.
- Returns: The user that bought the ticket.

### + void setBuyer
Changes the buyer of the ticket.
- Parameters:
  - **User** buyer: The new person who bought the ticket.

### + User getOwner
Returns the user that owns the ticket.
- Returns: The user that owns the ticket.

### + void setOwner
Changes the owner of the ticket.
- Parameters:
  - **User** owner: The new owner of the ticket.

### + Vehicle getVehicle
Returns the vehicle where the ticket is going to be used.
- Returns: The vehicle where the wicket is going to be used.

### void setVehicle
Changes the vehicle where the ticket is going to be used.
- Parameters
  - **Vehicle** vehicle: The vehicle where the ticket is going to be used.

### + Route[] getRoutes
Returns the entry and exit routes list.
- Returns: A routes list containing the entry and exit routes.

### + void setRoutes
Changes the "routes" list.
- Parameters:
  - **Route[]** routes: The new routes list.

### + Coupon getCoupon
Returns the coupon used to buy the ticket.
- Returns: The coupon used to buy the ticket.

### + void setCoupon
Changes the coupon used to buy the ticket.
- Parameters:
  - **Coupon** coupon: The new coupon used to buy the ticket.

### + String getName
Returns the ticket's name.
- Returns: The name of the ticket.

### + void setName
Changes the name of the ticket.
- Parameters
  - String **name**: The new name of the ticket.

### + int[] getPrice
Returns the price list containing the paid and the real price of the ticket.
- Returns: The price list.

### + void setPrice
Changes the price list.
- Parameters:
  - **int[]** price: The new price list.

### + boolean isAvailable
Returns the current availability of the ticket.
- Returns: Current ticket availability.

### + void setAvailable
Changes the availability status of the ticket.
- Parameters
  - boolean **available**: The new availability state of the ticket.

### + Subscription getSubscription
Returns the subscription that bought the ticket.
- Returns: The subscription that bought the ticket.

### + void setSubscription
Changes the subscription that bought the ticket.
- Parameters:
  - **Subscription** subscription: The subscription that bought the ticket.