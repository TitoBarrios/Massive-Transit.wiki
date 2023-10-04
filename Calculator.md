This class makes almost all the logic of the program, takes a "DataCenter" object to receive all the data and process it.
# Attributes
- -Datacenter **dataCenter**: Object to manage all the data and make calculations with it.
# Constructor
Creates a new Calculator object and initializes the object "dataCenter".  
No parameters.
# Methods
## + void addWallet
Adds a quantity of money to the wallet of an user following the parameters.
- Parameters
  - int **userNumber**: The user list number in the data center list "users".
  - int **money**: The quantity of money that is going to be added to the user's wallet.
## + void deleteSubscription
Deletes the subscription selected by parameters.
- Parameters
  - int **userArrayNumber**: The user list number in the data center list "users".
  - int **subscriptionArrayNumber**: The subscription that is going to be deleted list number in the user's list "subscription".
## + boolean isDayForWork
Returns the data to know if a vehicle has to work in the day of the parameters based on the list of days of week in the parameters.
- Parameter
  - DayOfWeek[] **laboralDays**: The days of week when the vehicle has to work.
  - LocalDateTime **timeToCheck**: The date that is going to be compared with the "laboralDays".
- return **dayForWork**: It is true if the vehicle has to work, false if not.
## + boolean isEnoghMoney
Returns the data to know if a usar has the enough money to buy a ticket.
- Parameters
  - int **userNumber**: The user list number in the data center list "users".
  - VehicleType **vehicleType**: The type of vehicle to compare the price.
  - int **vehicleNumber**: The vehicle list number int a data center list.
- return **enoughMoney**: True if the user has the enough moeny to buy a ticket, false if not.
## + boolean isUserAvailable
Returns the data to know if no one has the user name of the parameters.
- Parameters
  - String **name**: The user name that is going to be compared.
- return **availability**: True if any one else has the user name of the parameters, false if not.
## + void editRoute
Changes the name of the routes selected from the column by parameters of the matrix "routes" in data center.
- Parameters
  - int **routeArrayNumber**: The number of the column of the matrix "routes" in data cneter which name is going to be changed.
  - String[] **routesName**: The new name of each route of the column selected.
## + Vehicle catchVehicle
Returns the vehicle in a list of data center selected by the parameters.
- Parameters
  - VehicleType **vehicleType**: With this we can know what list select form data center depending on the type of vehicle.
  - int **vehicleNumber**: The vehicle data center's list number.
## + Vehicle[] catchVehicles
Returns the whole data center's list of a type of vehicle.
- Parameters
  - VehicleType **vehicleType**: The type of vehicle to select a list of data center.
## + void checkSubscriptionPayment
Checks if a subscription has to be paid to create a ticket, if it is true, the user pays the subscription.
- Parameters
  - int **userArrayNumber**: The user data center's list number to check the subscriptions.
## + void checkVehiclesAvailability
Checks and changes the availability of a whole data center's vehicle list.
- Parameters
  - VehicleType **vehicleType**: The type of vehicle to check, this selects what list is going to be read.
## + VehicleType converIntToVehicleType
Returns the vehicle type associated with the integer in the parameters.
- Parameters
  - int **vehicleTypeInt**: Intteger associated with the vehicle type enum.
## + void createRoutes
Create a routes list using the parameter's data that is going to be stored in the "routes" matrix in data center.
- Parameters
  - int **stopsNumber**: The number of stops that is going to do the vehicle that implements this route.
  - String **initialTime**: The time when the route is going to start.
  - int[] **timeLapse**: The time between each stop.
  - int[] **daysActive**: Integer list that is going to be converted to a "DaysOfWeek" enum using "readLaboralDays" to let the vehicle know what days has to work.
## + void createSubscription
Creates a new subscription using the data in the parameters, this is going top be stored in the "subscription" list in the user.
- Parameters
  - int **userArrayNumber**: The user list number in the data center list "users".
  - int **dayOfWeekNumber**: The integer that is going to be converte into a "DaysOfWeek" enum using "readLaboralDays" method to let the subscription know when is going to buy the ticket automatically.
  - VehicleType **vehicleType**: The type of vehicle that the user is going to buy a ticket for.
  - int **vehicleArrayNumber**: The number of the selected by the user vehicle in the its data center's list.
  - int **routeEntryArrayNumber**: It identifies the route number in the "routes" vehicle list where the user is going to enter.
  - int **routeExitArrayNumber**: It identifies the route number in the "routes" vehicle list where the user is going to exit.
## + void createUser
Creates a new user with the data given by the parameters and stores it in the "users" list in data center.
- Parameters
  - String **name**: The new user's name.
  - String **password**: The new user's password.
## void createVehicle
Creates a new vehicle with the data given by the parameters and stores it in its respective data center's list depending of the type of vehicle.
- Parameters
  - String **plate**: The plate of the new vehicle.
  - VehicleType **vehicleType**: The type of vehicle.
  - String **company**: The company that owns the new vehicle.
  - int **price**: The price of the ticket.
  - int **capacity**: The maximum capacity of transportation.
  - int **routeNumber**: The column of the matrix "routes" that is going to use the vehicle.
## + boolean logIn
Returns the data to know if the user can log in comparing the data given by the parameters with the data in the list "users" of data center.
- Parameters
  - String **name**: The name of the user to log in.
  - String **password**: The password of the user to log in.
- return **logIn**: If it is true, the user can log in to his account, if it's false, the user can't log in.
## + boolean logInAdmin
Returns the data to know if the admin can log in comparing the data given by the parameters with the data in the first list box of the "users" list in data center.
- Parameters
  - String **name**: The name of the admin to log in.
  - String **password**: The password of the admin to log in.
- return **adminLogIn**: If it is true the admin can log in to his account, if it's false, tha admin can't log in.
## + DayOfWeek[] readLaboralDays
Returns a list of "DayOfWeek" enum depending on the associated list of integers given by the parameters.
- Parameters
  - int[] **laboralDaysNumber**: The list of numbers associated with the enum "DayOfWeek" to create a new list of this enum following this list values.
- return **daysOfWeek**: The list of the enum "DayOfWeek" converted from the list of associated integers.
## + int searchUserArrayNumber
Returns the number of the user in the list "users" in data center using the data given in the parameters.
- Parameters
  - String **name**: The name of the user that is going to be searched.
  - String **password**: The password of the user to be searched.
- return **arrayNumber**: The number in the "users" list of data center where is located the user searched.
## + LocalDateTime setLaboralDays
Returns the next laboral day using the data given in the parameters.
- Parameters
  - DayOfWeek[] **laboralDays**: The list of days that are considered as laboral.
  - LocalTime[] **time**: The time of the laboral days when the object has to work.
- return **timeForWork**: The date and the time when the object has to work.
## + void setUsersTicketAvailability
Changes the availability of a ticket following the parameters, searching it in the "ticketHistory" list of each user in the "users" list of data center.
- Parameters
  - Ticket **ticket**: The ticket that is going to be searched.
  - boolean **availability**: The new availability state of the ticket.
## + int getLastUserTicketNumber
Returns the last ticket list number in the list "ticketHistory" of the user given in the parameters as the number where is the user located in the list "users" of the data center. Non used method.
- Parameters
  - int **userNumber**: The user list number in the data center list "users".
- return **lastUserTicketArrayNumber**: The number in the list "ticketHistory" of the user's ticket.
## + DataCenter getDataCenter
Returns the "dataCenter" object that uses this class for the calculations.
- return **dataCenter**: The object that stores all the data.