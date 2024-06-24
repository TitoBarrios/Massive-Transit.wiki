This class is used to manage the arrays in the other classes.

## Constructor
This class is being used on a static way, so it has the default constructor.

## Methods
### + static T T[] combineArrays
Combines two or more arrays of the same class.
- Parameters
  - ...**T** arrays: The arrays to be combined.
- Returns: An array containing the combination of every array given.

### + static T searchElement
If it didn't find the element, throws an "ElementNotFoundException".
- Parameters
  - **T[]** list: The list where the element will be searched.
  - **T** element: The element to be searched.
- Returns: The element.

### + static int searchElementSlot
Returns the slot number of an element on a list, if it didn't find the element, throws an "ElementNotFoundException".
- Parameters
- Parameters
  - **T[]** list: The list where the element will be searched.
  - **T** element: The element to be searched.
- Returns: The element slot number.

### + static void deleteSlot
Deletes an slot of an array.
- Parameters
  - **T[]** list: The list to be modified.
  - **int** slot: The slot to be deleted.

### + static void deleteSlot
Deletes an slot of an array
- Parameters
  - **T[]** list: The list to be modified.
  - **T** element: The element to delete its slot.