This is the bundle of Lua functions returned by the `getCustomVariable` and `getAllVariables` methods!

### Methods
`getVariableKey():string`
- Returns the key of the variable.

`isActive():boolean`  
- Returns whether the variable is active.

`setActive([active:boolean])`  
This method sets whether the variable is active.
- `active` is a boolean representing whether to set the variable is active. Defaults to toggle if none is provided.

`getValue():number`
- Returns the value stored in the variable.

`setValue(value:number)`  
This method sets the value stored in the variable.
- `value` is a number representing the new value of the variable.