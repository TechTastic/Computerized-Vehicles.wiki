This is the bundle of Lua functions returned by the `Vehicle#getInteractables` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the interactable.

`getMass():number`
- Returns the mass of the interactable.

`getMotion():table`
- Returns the motion of the interactable along each axis as a table.

`getPosition():table`
- Returns the position of the interactable as a table.

`getOrientation():table`
- Returns the orientation of the interactable along each axis as a table.

`getDefinition():table`
- Returns the ***full*** JSON definition of the Vehicle.

`getCustomVariable(variableName:string):table`
- Returns the specified [Custom Variable](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables).

`getAllVariables():table`
- Returns a list of [Custom Variables](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables) with the keys being the variable names.

`getFuelTank():table`
- Returns a table representing the [Fuel Tank](https://github.com/TechTastic/Computerized-Vehicles/wiki/Fuel-Tank).