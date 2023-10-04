This class represents the Presenter, following the MVP pattern. It comunicates View with Model and controls the menu's logic. It has an object View to interact with the user and an object Calculator to make calculations about the data.
# Attributes
- -View **view**: View object to interact with the user, following the MVP pattern.
- -Calculator **calculate**: Calculator object from model package to make calculations, following the MVP pattern.
- -int option **option**: Global option integer, almost all the methods uses this integer to read the user preferences.
# Constructor
Creates a Presenter object, made to start the method run in the main method. Also it creates the view and calculate objects.  
No parameters.
# Methods
## + void registerAdmin
Creates the first user with default name and password, the program will take him as the administrator.
## + void showBill
Shows a bill with the data received in the parameters.
- Parameters
  - int **userNumber**: The user list number in the data center "users" list.
  - int **ticketNumber**: The ticket list number in the user list "ticketHistory".
## + void showCreateTicketMenu
Show the menu to let the user create a ticket.
- Parameters
  - VehicleType **vehicleType**: The type of vehicle selected by the user to create the ticket.
  - int **userNumber**: The user list number in the data center "users" list.
## + void showCreateSubscriptionMenu
Shows the menu to let the user create a subscription.
- Parameters
  - int **userNumber**: The user list number in the data center "users" list.
  - VehicleType **vehicleType**: The type of vehicle selected by the user to create the subscription.
## + void showCreateVehicleMenu
Show the menu to let the admin create a vehicle.
- Parameters
  - VehicleType **type**: The type of vehicle selected by the administrator to create the new vehicle.
## + void showRoutes
Shows the routes of a type of vehicle with its availability status.
- Parameters
  - VehicleType **type**: The type of vehicle selected by the user to see the routes.
## + void run
Shows the complete menu of the program
## + static void main
Starts the program, calls the method "registerAdmin" and then "run".
- Parameters
  - String[] **args**: The command line arguments.