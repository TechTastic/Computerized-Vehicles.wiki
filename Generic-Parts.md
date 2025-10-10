This is the bundle of Lua functions returned by the `Vehicle#getGenericParts` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the part.

`getMass():number`
- Returns the mass of the part.

`getMotion():table`
- Returns the motion of the part along each axis as a table.

`getPosition():table`
- Returns the position of the part as a table.

`getOrientation():table`
- Returns the orientation of the part along each axis as a table.