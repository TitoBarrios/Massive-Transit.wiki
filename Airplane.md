This class represents the object "Airplane" that inherits from "Vehicle". An airplane can transport passengers and sell products in the trip. It has the "Vehicle" class characteritics, a products catalogue and a description.
# Attributes
- -Product[] **catalogue**: The products list that the airplane can sell.
- -String **description**: The airplane's description.
- +static final int **MAX_PRODUCTS**: The maximum quantity of products that the airplane can have in its catalogue.
# Constructor
Creates a new airplane with the data given by the parameters, the lists are created taking into account the constants "MAX_PRODUCTS" for "catalogue".
- Parameters
  - String **plate**: The airplane's plate.
  - String **company**: The company that owns the airplane.
  - int **price**: The price of the ticket for this airplane.
  - int **capacity**: Maximum amount of people that can travel at the same time on this airplane.
  - Route[] **routes**: The list of routes that the airplane can travel.
# Methods
## + void addProduct
Adds a product to the catalogue if there is any space to.
- Parameters
  - Product **product**: The product that is going to be added.
## + void setCatalogue
Changes the catalogue with the parameter's one.
- Parameters
  - Product[] **catalogue**: The new catalogue for the airplane.
## + void setDescription
Changes the airplane's description with the parameter's one.
- Parameters
  - String **description**: The new description for the airplane.
## + Product[] getCatalogue
Returns the list of products (catalogue) of the airplane.
- return **catalogue**: The products list that the airplane can sell.
## + String getDescription
Returns the airplane's description.
- return **description**: The airplane's description.