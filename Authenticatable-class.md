# [Authenticatable](https://github.com/NanoBob/Nano-ORM/blob/master/server/framework/classes/DbClass/Authenticatable.lua)
The Authenticatable class is the base interface for a class which is stored in the database, and can be accessed with a password. For example a user account, which can be logged in with the combination of a name and a password.

If you wish to authenticate an instance of a subclass of Authenticatable, use the `authenticate()` method. If you have not yet created the instance, use the [AuthenticatablesManager](https://github.com/NanoBob/Nano-ORM/wiki/AuthenticatablesManager) instead

## Super class

Authenticatable a sub class of the [DbClass](https://github.com/NanoBob/Nano-ORM/wiki/DbClass-class) class. 

## Methods

#### `setAuthenticationkey(key)`

This sets the name of the database key to be used whilst authenticating. For example a username, or name like in the example below.

##### `authenticate(authenticationKey,password,callback)`
This will attempt to authenticate the instance of the class.  
the `authenticationKey` parameter is the value the field with the name of the authenticationKey should have, for example if the authenticationKey set by `setAuthenticationKey(key)` is `"username"` then this parameter could be `"nanobob"`.  
the `password` parameter is the value the password is expected to be.  
the `callback` parameter is a function which will be called with the result of the authentication. This will be either true or false.


##### `handlePasswordVerification(callback,verified)`
This is the internal function used to handle the callback of the `authenticate` method

##### `setPassword(password)`
Updates the password of the instance, this takes care of hashing, and salts the password for you.

## Example

```lua
Player = inherit(Authenticatable,"Player")
Player:setAuthenticationkey("name")

Player.tableName = "player"

Player:string("name")
Player:int("model")
Player:position()
Player:rotation()

function Player:dataConstructor(success)
	if success then
		self:linkElement()
	else
		self:destroy()
	end
end

function Player:newConstructor(name)
	self.name = name
	self:linkElement()
end

function Player:destructor()
	if self.element then
		self.name = getPlayerName(self.element)
		self.x, self.y, self.z = getElementPosition(self.element)
		self.rx, self.ry, self.rz = getElementRotation(self.element)
		self.model = getElementModel(self.element)
		self:save()
	end
end

function Player:linkElement()
	self.element = getPlayerFromName(self.name)
	if not self.element then
		return
	end
	setCameraTarget(self.element,self.element)
	fadeCamera(self.element,true)
	spawnPlayer(self.element,self.x or 0,self.y or 0,self.z or 3,self.rz or 0,self.model or 7)
end
```

An example of the usage of this class can be found in the [AuthenticatablesManager wiki page](https://github.com/NanoBob/Nano-ORM/wiki/AuthenticatablesManager)