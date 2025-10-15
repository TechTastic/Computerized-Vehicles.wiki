This is the bundle of Lua functions returned by the `Vehicle#getSeats` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the seat.

`getMass():number`
- Returns the mass of the seat.

`getMotion():table`
- Returns the motion of the seat along each axis as a table.

`getPosition():table`
- Returns the position of the seat as a table.

`getOrientation():table`
- Returns the orientation of the seat along each axis as a table.

`getDefinition():table`
- Returns the ***full*** JSON definition of the Vehicle.

`getCustomVariable(variableName:string):table`
- Returns the specified [Custom Variable](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables).

`getAllVariables():table`
- Returns a list of [Custom Variables](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables) with the keys being the variable names.

`getRider():string`
- Returns the UUID of the current rider or nil if there is no rider.

`removeRider()`  
This method ejects the current rider.

`setRider(id:string[, facesForward:boolean]):boolean`  
This method attempts to seat the provided entity in the seat.
- `id` is a string representing the UUID of the new rider.
- `facesForward` is a boolean representing whether to force the entity to face forwards, defaults to true.
- Returns whether the seating was successful.

`getGuns():table`  
- Returns a table representing a list of [Guns](https://github.com/TechTastic/Computerized-Vehicles/wiki#gun) for the seat.