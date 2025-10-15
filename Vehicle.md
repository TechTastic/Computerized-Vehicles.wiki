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

`getCustomVariable(variableName:string):table`
- Returns the specified [Custom Variable](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables).

`getAllVariables():table`
- Returns a list of [Custom Variables](https://github.com/TechTastic/Computerized-Vehicles/wiki/Computed-Variables) with the keys being the variable names.

`getSpeed():number`
- Returns the indicated speed of the Vehicle.

`isBeingFueled():boolean`
- Returns whether the Vehicle is actively being refueled.

`getFuelTank():table`
- Returns a table representing the [Fuel Tank](https://github.com/TechTastic/Computerized-Vehicles/wiki/Fuel-Tank).

`getEngines():table`
- Returns a table representing a list of [Engines](https://github.com/TechTastic/Computerized-Vehicles/wiki/Engine).

`getSeats():table`
- Returns a table representing a list of [Seats](https://github.com/TechTastic/Computerized-Vehicles/wiki/Seat).

`getGuns():table`
- Returns a table representing a list of [Guns](https://github.com/TechTastic/Computerized-Vehicles/wiki/Gun).

`getGenericParts():table`
- Returns a table representing a list of [Generic Parts](https://github.com/TechTastic/Computerized-Vehicles/wiki/Generic-Parts).

`getGroundDevices():table`
- Returns a table representing a list of [Ground Devices](https://github.com/TechTastic/Computerized-Vehicles/wiki/Ground).

`getInteractables():table`
- Returns a table representing a list of [Interactables](https://github.com/TechTastic/Computerized-Vehicles/wiki/Interactable).

`getPropellors():table`
- Returns a table representing a list of [Propellors](https://github.com/TechTastic/Computerized-Vehicles/wiki/Propellor).

`addPart(id:string, slot:number):table`  
This method attempts to install a new part in the given slot.
- `id` is a string that represents the item ID of the new part.
- `slot` is a number that represents the slot index to install the new part into.
- Returns the Part added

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

`getBrakeLevel():number`
- Returns the current brake level of the Vehicle.

`setBrakeLevel(brakeLevel:number)`  
This method sets the brake level of the Vehicle.
- `brakeLevel` is a number representing the new brake level between 0 and 1.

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