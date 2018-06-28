# [DbClass](https://github.com/NanoBob/Nano-ORM/blob/master/server/framework/classes/DbClass.lua)
The DbClass is the base interface for a class which has to be stored in the database. This does mean that you should not create an instance of the class, as it is only meant to be inherited.

## super class

DbClass is a sub class of the [Object](https://github.com/NanoBob/Nano-ORM/wiki/Object-class) class

## Fields
The following static fields can be set on the subclasses 

```tableName```
the tableName field specifies what the name of the table in the database will be.

## Methods

#### `constructor`
The constructor is called when a new instance of a subclass of DbClass is created. The constructor should only ever be called when creating a new instance which does not yet exist in the database. The only restriction is that you can not pass a value of the type `"table"` as the only variable to the constructor. As this is used internally.
The constructor should not be overwritten in a sub class

#### `newConstructor (  )`
The new constructor method i called after you create a new instance of a subclass of DbClass.
```lua
Vehicle = inherit(DbClass)

Vehicle:new(model,x,y,z) -- this will call the newConstructor method with the model and x,y,z parameters
```

#### `dataConstrcutor ( bool success )`
The dataConstructor method is called after you create a new instance of a class through a [selector](https://github.com/NanoBob/Nano-ORM/wiki/Selector-class) the success parameter specifies if the instance was not found in the database for whatever reason.

#### `setupDatabase ( bool override)`
The setupDatabase method creates the database table, and the columns if they do not yet exist. This is automatically called when the first instance of the class is created. If you wish to call it manually afterwards pass `true` to the `override` parameter.

#### `getDatabase ()`
The getDatabase method returns the database used by the framework

#### `delete()`
The delete deletes the instance from the database, and destroys the instance.

#### `requestData ()`
The requestData method attempts to load data from the database, you can call this function to refresh the data from the database and apply it to the instance.

#### `loadVariable (key, value)`
The loadVariable method loads a variable from the database, this function is used internally and shouldn't be called.

#### `saveVariable (key)`
The saveVariable method returns proper data type for a instance variable to be saved, this function is used internally and shouldn't be called

#### `save([function callback])`
The save method saves any of the current instance variables which have a corresponding database column to the database. You can specify a callback which is called after saving with the following parameters: `callback(self,id)`
Where self is the instance that was saved, and id the id that the instance was inserted to in the database. The callback is only called when the record is inserted, not when it is updated.

#### `insert(callback)`
The insert method insert a new record of the current instance into the database, this function is used internally and shouldn't be called

#### `update() `
The update method updates the existing record of the current instance into the database,, this function is used internally and shouldn't be called

### Database field functions
The following functions are the function responsible for creating the database columns. These should be called on the class, not the instance, typically after the class was created.

#### `registerDatabaseVariable(string key, string dataType)`
Created a column in the database table with the key as column name, and dataType as the data type.

#### `int(key, [digits = 11])`
Wrapper function for creating an interger column of a specific ammount of digits.

#### `float (key, [digits = 22, decimalDigits = 11])`
Wrapper function for creating a float column of a specific ammount of digits and decimal digits.

#### `string (key)`
Wrapper function for creating a text column

#### `json (key)`
Wrapper function for creating a jsoncolumn

#### `position()`
Wrapper function for creating 3 float columns, with 5 regular digits, and 5 decimal digits.
The column names will be `x` `y` and `z`

#### `rotation()`
Wrapper function for creating 3 float columns, with 3 regular digits, and 4 decimal digits.
The column names will be `rx` `ry` and `rz`

#### `rgb()`
Wrapper function for creating 3 integer columns of 3 digits each
The column names will be `r` `g` and `b`

#### `foreign(key)`
Wrapper function for creating a column for a relation with another table

### The following methods are for creating a [selector](https://github.com/NanoBob/Nano-ORM/wiki/Selector-class)

#### `createSelector`
Interal class for creating a selector

#### `Select`
Wrapper for createSelector

#### `find(callback, id)`
Creates a selector which selects an instance of the target type with the specified id, and calls the callback with the instance as parameter.

#### `all(callback)`
Creates a selector which select all instances of the target type, and calls the callback with a table of all the instances

### The following methods are for relations between different classes

#### `has(callback, key, targetClass)`
Creates a selector which calls the callback with a table of all instances of targetClass where the target instance references the "local" instance by id.

#### `belongsTo(callback, key, targetClass)`
Creates a selector which calls the callback with a table of all instances of targetClass where the "local" instance references the target instance by id.


## Resource stopping and DbClasses
When the resource is stopped, any instance of DbClass will automaticly be destroyed, thus the `destructor()` method will be called. It is recommended you save the instance at this point.
```lua
Player = inherit(Authenticatable,"Player")
Player:setAuthenticationkey("username")

Player.tableName = "player"

Player:string("username")
Player:string("name")
Player:int("model")
Player:position()
Player:rotation()

function Player:newConstructor(username,password,element)
	self.username = username
	self:setPassword(password)
	self:linkElement(element)
	self:save()
end

function Player:destructor()
	if not isElement(self.element) then
		return
	end
	self.name = getPlayerName(self.element)
	self.x, self.y, self.z = getElementPosition(self.element)
	self.rx, self.ry, self.rz = getElementRotation(self.element)
	self.model = getElementModel(self.element)
	self:save()
end
```
This would also mean calling `instance:destroy()` would save the instance as well to the database.

