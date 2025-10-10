# Vehicle API

The **Vehicle API** is available to Command Computers and has a few methods of note.  
*Note: Use `/data get entity <entity UUID> uniqueUUID` to get the **Unique UUID** of the target vehicle.*

### Methods
`getVehicle(id:string):table`  
This method takes in the Unique UUID of an existing vehicle and returns the target [Vehicle]()!
- `id` is a string representing the Unique UUID of the Vehicle.
- Returns a table representing a Vehicle

`getAllVehiclesInArea(min:table, max:table):table`  
This method takes in two vectors for the minimum position and the maximum position of the target area and returns all vehicles within the area!
- `min` is a table representing the minimum position of the target area.
- `max` is a table representing the maximum position of the target area.
- Returns a table representing a list of all Vehicles within the target area.

`deleteVehicle(id:string)`  
This method takes in the Unique UUID of an existing vehicle and deletes it!
- `id` is a string representing the Unique UUID of the Vehicle.

`spawnVehicle(id:string[, pos:table[, rot:table[, motion:table[, mud:number]):table`  
This method takes in an item ID (along with other optional parameters) and spawns and returns a new vehicle matching the provided parameters!`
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

-getOrientation():table`
- Returns the orientation of the Vehicle along each axis as a table.

`getDefinition():table`
- Returns the ***full*** JSON definition of the Vehicle.

`getSpeed():number`
- Returns the indicated speed of the Vehicle.

`isBeingFueled():boolean`
- Returns whether the Vehicle is actively being refueled.

`getFuelTank():table`
- Returns a table representing the FuelTank.

`getEngines():table`
- Returns a table representing a list of Engines.

`getSeats():table`
- Returns a table representing a list of Seats.

`getGuns():table`
- Returns a table representing a list of Guns.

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
- `throttle` is a number representing the new throttle between 0 and 1.