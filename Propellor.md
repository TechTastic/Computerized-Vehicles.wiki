This is the bundle of Lua functions returned by the `Vehicle#getPropellors` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the propellor.

`getMass():number`
- Returns the mass of the propellor.

`getMotion():table`
- Returns the motion of the propellor along each axis as a table.

`getPosition():table`
- Returns the position of the propellor as a table.

`getOrientation():table`
- Returns the orientation of the propellor along each axis as a table.

`getAirstreamLinearVelocity():number`
- Returns the airstream linear velocity of the propellor.