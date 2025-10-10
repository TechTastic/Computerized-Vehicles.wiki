This is the bundle of Lua functions returned by the `Vehicle#getGroundDevices` method!  
*Note: Each method for this table have a built-in validation check for if the tank still exists!*

### Methods
`getUniqueId():string`
- Returns the Unique UUID of the ground device.

`getMass():number`
- Returns the mass of the ground device.

`getMotion():table`
- Returns the motion of the ground device along each axis as a table.

`getPosition():table`
- Returns the position of the ground device as a table.

`getOrientation():table`
- Returns the orientation of the ground device along each axis as a table.

`isFlat():boolean`
- Returns whether the device is flat.

`setFlat(flat:boolean)`  
This method deflates or inflates the device.
- `flat` is a boolean representing wither to deflate or inflate the device.

`getAngularVelocity():number`
- Returns the angular velocity of the device.

`getAngularPosition():number`
- Returns the angular position of the device.

`getHeight():number`
- Returns the height of the device.

`getWidth():number`
- Returns the width of the device.