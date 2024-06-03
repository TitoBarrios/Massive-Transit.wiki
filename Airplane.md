## Overview
This class represents the object "Airplane" that inherits from "Vehicle".  
It has the "Vehicle" class characteritics and a description.

## Attributes
- String **description**: The airplane's description.

## Constructor
### Airplane(Company company, String plate, RouteSequence routeSeq, int price, int capacity)
Creates a new airplane with the inherited constructor.
- Parameters
  - Company **company**: The airplane's owner.
  - String **plate**: The airplane's plate.
  - RouteSequence **routeSeq**: The route sequence that the airplane will follow.
  - int **price**: The price of the ticket for this airplane.
  - int **capacity**: Maximum amount of people that can travel at the same time on this airplane.

## Methods
### + String getDescription()
- Returns: The airplane's description.

### + void setDescription()
Changes the airplane's description with the parameter's one.
- Parameters
  - String **description**: The new description for the airplane.