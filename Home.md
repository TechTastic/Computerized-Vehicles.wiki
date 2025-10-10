# Vehicle API

The **Vehicle API** is available to Command Computers and has a few methods of note.  
*Note: Use `/data get entity <entity UUID> uniqueUUID` to get the **Unique UUID** of the target vehicle.*

### Methods
`getVehicle(id:string):table`  
This method takes in the Unique UUID of an existing vehicle and returns the target [Vehicle](https://github.com/TechTastic/Computerized-Vehicles/wiki#vehicle)!
- `id` is a string representing the Unique UUID of the Vehicle.
- Returns a table representing a Vehicle.

`getAllVehiclesInArea(min:table, max:table):table`  
This method takes in two vectors for the minimum position and the maximum position of the target area and returns all [Vehicles](https://github.com/TechTastic/Computerized-Vehicles/wiki#vehicle) within the area!
- `min` is a table representing the minimum position of the target area.
- `max` is a table representing the maximum position of the target area.
- Returns a table representing a list of all Vehicles within the target area.

`deleteVehicle(id:string)`  
This method takes in the Unique UUID of an existing [Vehicle](https://github.com/TechTastic/Computerized-Vehicles/wiki#vehicle) and deletes it!
- `id` is a string representing the Unique UUID of the Vehicle.

`spawnVehicle(id:string[, pos:table[, rot:table[, motion:table[, mud:number]):table`  
This method takes in an item ID (along with other optional parameters) and spawns and returns a new [Vehicle](https://github.com/TechTastic/Computerized-Vehicles/wiki#vehicle) matching the provided parameters!`
- `id` is a string representing the item ID of the IV/MTS vehicle item.
- `pos` is a table representing the position of the new Vehicle.
- `rot` is a table representing the orientation along each axis of the new Vehicle.
- `motion` is a table representing the movement along each axis of the new Vehicle.
- `mud` is a number representing the accumulated mud of the new Vehicle.
- Returns a table representing the new Vehicle.

`getAllPossibleVehicles():table`
- Returns a list of all item IDs associated with an IV/MTS vehicle.

`getAllPossibleParts():table`
- Returns a list of all item IDs associated with an IV/MTS part.

---

## Vehicle

This is the bundle of Lua functions returned by the above methods!  
*Note: Each method for this table have a built-in validation check for if the Vehicle still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the Vehicle.

`getMass():number`
- Returns the mass of the Vehicle.

`getMotion():table`
- Returns the motion of the Vehicle along each axis as a table.

`getPosition():table`
- Returns the position of the Vehicle as a table.

`getOrientation():table`
- Returns the orientation of the Vehicle along each axis as a table.

`getDefinition():table`
- Returns the ***full*** JSON definition of the Vehicle.

`getSpeed():number`
- Returns the indicated speed of the Vehicle.

`isBeingFueled():boolean`
- Returns whether the Vehicle is actively being refueled.

`getFuelTank():table`
- Returns a table representing the [FuelTank](https://github.com/TechTastic/Computerized-Vehicles/wiki#fueltank).

`getEngines():table`
- Returns a table representing a list of Engines.

`getSeats():table`
- Returns a table representing a list of Seats.

`getGuns():table`
- Returns a table representing a list of [Guns](https://github.com/TechTastic/Computerized-Vehicles/wiki#gun).

`addPart(id:string, slot:number)`  
This method attempts to install a new part in the given slot.
- `id` is a string that represents the item ID of the new part.
- `slot` is a number that represents the slot index to install the new part into.

`removePart(slot:number)`  
This method removes the part in the provided slot.
- `slot` is a number repsenting the slot index of the part to remove.

`getVariants():table`
- Returns a list of all variants/subnames of the Vehicle.

`changeVariant(variant:string)`  
This method changes the variant/subname of the Vehicle to the given variant/subname.
- `variant` is a string representing the subname of the new variant.

`setMudAccumulation(mud:number)`  
This method sets the mud accumulation of the Vehicle.
- `mud` is a number representing the accumulation of mud in a 0 - 100 range.

`getThrottle():number`
- Returns the current throttle of the Vehicle.

`setThrottle(throttle:number)`  
This method sets the throttle of the Vehicle.
- `throttle` is a number representing the new throttle of 0 or 1.

`getBrakeLevel():number`
- Returns the current brake level of the Vehicle.

`setBrakeLevel(brakeLevel:number)`  
This method sets the brake level of the Vehicle.
- `brakeLevel` is a number representing the new brake level of 0 or 1.

`isParkingBrakeActive():boolean`
- Returns whether the parking brake is active.

`setParkingBrakeActive([active:boolean])`  
This method, when provided a boolean, sets the parking brake. Otherwise, it will toggle the parking brake.
- `active` is an optional boolean representing whether to activate or deactivate the parking brake.

`getTurningInput():number`
- Returns the turning angle of the Vehicle.

`setTurningInput(angle:number)`  
This method sets the turning input angle of the Vehicle.
- `angle` is a number representing the new turning angle in degrees.

`isHornActive():boolean`
- Returns whether the horn is active.

`setHornActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the horn. Otherwise, it will toggle the horn.
- `active` is an optional boolean representing whether to activate or deactivate the horn.

`isTurnSignalActive(left:boolean):boolean`  
This method determines whether the left or right turn signals are active depending on the provided boolean.
- `left` is a boolean representing whether to check the left or right turn signal.
- Returns whether the determined turn signal is active.

`setTurnSignalActive(left:boolean[, active:boolean])`  
This method activates or deactivates the left or right turn signals when provided the second optional boolean, otherwise it will toggle the target turn signal.
- `left` is a boolean representing whether to set the left or right turn signal.
- `active` is an optional boolean representing whether to activate or deactivate the parking brake.

`isHeadLightActive():boolean`
- Returns whether the headlights are active.

`setHeadLightActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the headlights. Otherwise, it will toggle the headlights.
- `active` is an optional boolean representing whether to activate or deactivate the headlights.

`isLandingLightActive():boolean`
- Returns whether the landing light is active.

`setLandingLightActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the landing light. Otherwise, it will toggle the landing light.
- `active` is an optional boolean representing whether to activate or deactivate the landing light.

`isNavLightsActive():boolean`
- Returns whether the navigation lights is active.

`setNavLightsActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the navigation lights. Otherwise, it will toggle the navigation lights.
- `active` is an optional boolean representing whether to activate or deactivate the navigation lights.

`isRunningLightActive():boolean`
- Returns whether the running light is active.

`setRunningLightActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the running light. Otherwise, it will toggle the running light.
- `active` is an optional boolean representing whether to activate or deactivate the running light.

`isStrobeLightActive():boolean`
- Returns whether the strobe light is active.

`setStrobeLightActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the strobe light. Otherwise, it will toggle the strobe light.
- `active` is an optional boolean representing whether to activate or deactivate the strobe light.

`isTaxiLightActive():boolean`
- Returns whether the taxi light is active.

`setHornActive([active:boolean])`  
This method, when provided a boolean, activates or deactivates the taxi light. Otherwise, it will toggle the taxi light.
- `active` is an optional boolean representing whether to activate or deactivate the taxi light.

---

## FuelTank

This is the bundle of Lua functions returned by the `Vehicle#getFuelTank` method!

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

---

## Engine

This is the bundle of Lua functions returned by the `Vehicle#getEngines` method!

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

---

## Seat

This is the bundle of Lua functions returned by the `Vehicle#getSeats` method!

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

---

## Gun

This is the bundle of Lua functions returned by the `Vehicle#getGuns` and `Seat#getGuns` methods!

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

`setAmmo(id:string[, amount:number])`  
This method reloads the gun with the ammo corresponding to the provided item ID.
- `id` is a string representing the item ID of the bullet.
- `amount` is a number representing the amount to reload, defaults to 0;

`tryToReload(id:string[, swap:boolean]):boolean`  
This method attempts to reload the gun using the ammo corresponding to the provided item ID.
- `id` is a string representing the item ID of the bullet.
- `swap` is a boolean representing whether to swap out the bullets if full, defaults to false.
- Returns whether the gun was successfully reloaded.