The **Vehicle API** is available to Command Computers and has a few methods of note.  
*Note: Use `/data get entity <entity UUID> uniqueUUID` to get the **Unique UUID** of the target vehicle.*

## API
- `vehicles`

### Methods
`getVehicle(id:string):table`  
This method takes in the Unique UUID of an existing vehicle and returns the target [Vehicle](https://github.com/TechTastic/Computerized-Vehicles/wiki/Vehicle)!
- `id` is a string representing the Unique UUID of the Vehicle.
- Returns a table representing a Vehicle.

`getAllVehiclesInArea(min:table, max:table):table`  
This method takes in two vectors for the minimum position and the maximum position of the target area and returns all [Vehicles](https://github.com/TechTastic/Computerized-Vehicles/wiki/Vehicle) within the area!
- `min` is a table representing the minimum position of the target area.
- `max` is a table representing the maximum position of the target area.
- Returns a table representing a list of all Vehicles within the target area.

`deleteVehicle(id:string)`  
This method takes in the Unique UUID of an existing [Vehicle](https://github.com/TechTastic/Computerized-Vehicles/wiki/Vehicle) and deletes it!
- `id` is a string representing the Unique UUID of the Vehicle.

`spawnVehicle(id:string[, pos:table[, rot:table[, motion:table[, mud:number]):table`  
This method takes in an item ID (along with other optional parameters) and spawns and returns a new [Vehicle](https://github.com/TechTastic/Computerized-Vehicles/wiki/Vehicle) matching the provided parameters!`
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

`getAllPossibleBullets():table`
- Returns a list of all item IDs associated with an IV/MTS bullet.