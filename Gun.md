This is the bundle of Lua functions returned by the `Vehicle#getGuns` and `Seat#getGuns` methods!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the gun.

`getMass():number`
- Returns the mass of the gun.

`getMotion():table`
- Returns the motion of the gun along each axis as a table.

`getPosition():table`
- Returns the position of the gun as a table.

`getOrientation():table`
- Returns the orientation of the gun along each axis as a table.

`getDefinition():table`
- Returns the ***full*** JSON definition of the Vehicle.

`getCustomVariable(variableName:string):table`
- Returns the specified [Custom Variable](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables).

`getAllVariables():table`
- Returns a list of [Custom Variables](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables) with the keys being the variable names.

`setAmmo(id:string[, amount:number])`  
This method reloads the gun with the ammo corresponding to the provided item ID.
- `id` is a string representing the item ID of the bullet.
- `amount` is a number representing the amount to reload, defaults to 0;

`tryToReload(id:string[, swap:boolean]):boolean`  
This method attempts to reload the gun using the ammo corresponding to the provided item ID.
- `id` is a string representing the item ID of the bullet.
- `swap` is a boolean representing whether to swap out the bullets if full, defaults to false.
- Returns whether the gun was successfully reloaded.