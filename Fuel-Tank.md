This is the bundle of Lua functions returned by the `Vehicle#getFuelTank` and `Interactable#getFuelTank` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the tank.

`getMass():number`
- Returns the mass of the tank.

`getFluidLevel():number`
- Returns the current fluid level of the tank.

`getMaxLevel():number`
- Returns the capacity of the tank.

`getFluid():string`
- Returns the ID of the current fluid in the tank.

`manuallySet([fluid:string[, level:number]])`  
This method sets the fluid and level within the tank.
- `fluid` is a string representing the ID of the new fluid. If not provided, it will default to `"wildcard:"`.
- `level` is a number representing the new level of fluid. If not provided, it will default to the max capacity.

`fill([fluid:string[, amount:number[, simluate:boolean]]]):number`  
This method attempts to fill the tank.
- `fluid` is a string representing the ID of the new fluid. If not provided, it will default to `"wildcard:"`.
- `level` is a number representing the new level of fluid. If not provided, it will default to the remaining capacity.
- `simulate` is a boolean representing whether or not to *actually* fill the tank.
- Returns the remaining amount that could not go in the tank.

`drain([fluid:string[, amount:number[, simluate:boolean]]]):number`  
This method attempts to drain the tank.
- `fluid` is a string representing the ID of the fluid. If not provided, it will default to `"wildcard:"`.
- `level` is a number representing the new level of fluid. If not provided, it will default to the current level.
- `simulate` is a boolean representing whether or not to *actually* drain the tank.
- Returns the amount that was drained.

`clear()`  
This method clears all the fluid out of the tank.

`getExplosiveness():number`
- Returns the explosive potential of the tank.