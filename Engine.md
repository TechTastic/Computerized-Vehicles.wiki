This is the bundle of Lua functions returned by the `Vehicle#getEngines` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the engine.

`getMass():number`
- Returns the mass of the engine.

`getMotion():table`
- Returns the motion of the engine along each axis as a table.

`getPosition():table`
- Returns the position of the engine as a table.

`getOrientation():table`
- Returns the orientation of the engine along each axis as a table.

`getDefinition():table`
- Returns the ***full*** JSON definition of the Vehicle.

`getCustomVariable(variableName:string):table`
- Returns the specified [Custom Variable](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables).

`getAllVariables():table`
- Returns a list of [Custom Variables](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables) with the keys being the variable names.

`isMagnetoActive():boolean`
- Returns whether the magneto is active.

`setMagnetoActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the magneto. Otherwise, it will toggle the magneto.
- `active` is an optional boolean representing whether to activate or deactivate the magneto.

`isInLiquid():boolean`
- Returns whether the engine is in liquid.

`startEngine()`  
This method starts the engine.

`handStartEngine()`  
This method starts the engine by hand.

`autoStartEngine()`  
This method autostarts the engine.

`stallEngine(signal:string)`  
This method stalls the engine based on the provided signal.
- `signal` is a string representing the Signal enum. Possible values included:
  - `HS_ON`
  - `AS_ON`
  - `BACKFIRE`
  - `SHIFT_UP`
  - `SHIFT_DOWN`
  - `SHIFT_NEUTRAL`
  - `BAD_SHIFT`
  - `START`
  - `INACTIVE`
  - `FUEL_OUT`
  - `DEAD_VEHICLE`
  - `INVALID_DIMENSION`
  - `TOO_SLOW`
  - `DROWN`
  - `DAMAGE`
  - `LINK`

`backfireEngine()`  
This method causes the engine to backfire.

`badshiftEngine()`  
This method stalls the engine like a bad shift would.

`shiftUp():boolean`  
This method shifts the gear up.
- Returns whether the shift up was successful.

`shiftDOwn():boolean`  
This method shifts the gear down.
- Returns whether the shift down was successful.

`shiftNeutral()`  
This method shifts the engine into neutral.

`getCurrentGear():number`
- Returns the current gear of the engine.