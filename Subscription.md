This class represents an object "Subscription" that charge the user and creates automatically the ticket that the user is subscribed for using the information provided by the constructor.

## Attributes
- **User** subscriber: The subscriber of this subscription.
- **Route[]** routes: The entry and exit of the route sequence to buy the ticket.
- **DayOfWeek** dayOfWeek: The day of the week that this subscription will buy the ticket automatically.
- **RouteSequence** routeSeq: The route sequence where the user subscribed.
- **ArrayList<Ticket>** bought: The tickets bought by this subscription.

## Constructor
### Subscription(User subscriber, DayOfWeek dayOfWeek, RouteSequence routeSeq, Route[] routes)
Creates a new subscription with the data given by the parameters and adds the subscription to the user.
- Parameters
  - **User** subscriber: The subscriber of this subscription.
  - **DayOfWeek** dayOfWeek: The day of the week that this subscription will buy the ticket automatically.
  - **RouteSequence** routeSeq: The route sequence where the user subscribed.
  - **Route[]** routes: The entry and exit of the route sequence to buy the ticket.

## Methods
### + void add
Adds a ticket to the list "bought".
- Parameters:
  - **Ticket** ticket: The ticket to be added.

### + User getSubscriber
Returns the subscriber of this subscription.
- Returns: The subscriber.

### + DayOfWeek getDayOfWeek
Returns the day of week that the subscription is using to create the tickets.
- Returns: The day of the week that this subscription will buy the ticket automatically.

### + void setDayOfWeek
Replaces the day of week used to buy the tickets.
- Parameters
  - **DayOfWeek** dayOfWeek: The day of week when the subscription buy the tickets.

### + RouteSequence getRouteSequence
Returns the route sequence used to buy the tickets.
- Returns: The route sequence used to buy the tickets.

### + void setRouteSequence
Replaces the current route sequence with another one.
- Parameters
  - **RouteSequence** routeSeq: The new route sequence to buy tickets.

### + Route[] getRoutes
Returns the array "routes".
- Returns: The array "routes".

### + void setRoutes
Replaces the current array "routes" with another one.
- Parameters
  - **Route[]** routes: The new array to replace "routes".

### + Ticket[] getTickets
Creates a new array from the list "bought" and returns it.
- Returns: The new array created from the list "bought".

### + void delete
Deletes this object from the user's array "subscriptions".