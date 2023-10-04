This class represents the object "Ship" that inherits from "Vehicle". A ship can transport passengers and sell products in the trip. It has the "Vehicle" class characteritics and a products catalogue.
# Attributes
- -Product[] **catalogue**: The products list that the ship can sell.
- +static final int **MAX_PRODUCTS**: The maximum quantity of products that the ship can have in its catalogue.
# Constructor
Creates a new ship with the data given by the parameters, the lists are created taking into account the constants "MAX_PRODUCTS" for "catalogue".
- Parameters
  - String **plate**: The plate of the ship.
  - String **company**: The company that owns the ship.
  - int **price**: The price of the ticket for this ship.
  - int **capacity**: Maximum amount of people that can travel at the same time on this ship.
  - Route[] **routes**: The list of routes that the ship can travel.
# Methods
## + void addProduct
Adds a product to the catalogue if there is any space to.
- Parameters
  - Product **product**: The product that is going to be added.
## + void setCatalogue
Changes the catalogue with the parameter's one.
- Parameters
  - Product[] **catalogue**: The new catalogue for the ship.
## + Product[] getCatalogue
Returns the list of products (catalogue) of the ship.
- return **catalogue**: The products list that the ship can sell.