# [Database](https://github.com/NanoBob/Nano-ORM/blob/master/server/framework/classes/Database.lua)

The database class is your gateway to the database. Database credentials are stored in the [database's config file](https://github.com/NanoBob/Nano-ORM/wiki/Database-config)

If you use sub classes of the DbClass you won't need to use the database class yourself, but it's always available in case you do want to do stuff manually.

## super class

Database is a sub class of the [Singleton ](https://github.com/NanoBob/Nano-ORM/wiki/Database-class) class,meaning creating a new instance of it will always return the same instance.

## Methods

#### `constructor()`
Establishes connection with the database server

#### `create()`
Used for creating database tables, or modifying the structure 
**WARNING** this function does not use a callback and freezes until the mysql server finishes operation, use with caution!

#### `exec(...)`
Executed a mysql query, with any parameters passed along to it.

#### `query(callback,query,...)`
Executes a mysql query, with any parameters passed along to it., calling the callback function with the results of the query. Typically used for select queries.

#### `queryCallback(callback,queryHandle)`
Internal function that handles the data returned by a query, and calls your callback.

#### `insert(callback,query,...)`
Very similar to the `exec(...)` method, however this does allow you to specify a callback, which will pass the id of the inserted row as parameter.

#### `insertCallback(callback,queryHandle)`
Internal function that handles the data returned by an insert query, and calls your callback.

## Resource shutdown and DbClasses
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

function Player:dataConstructor(success)

end

function Player:newConstructor(username,password,element)
	self.username = username
	self:setPassword(password)
	self:linkElement(element)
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
This would also mean called `instance:destroy()` would save the instance as well to the database.
