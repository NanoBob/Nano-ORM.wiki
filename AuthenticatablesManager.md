# [AuthenticatablesManager](https://github.com/NanoBob/Nano-ORM/blob/master/server/framework/managers/AuthenticatablesManager.lua)

The AuthenticatablesManager class is the easy way to authenticate an instance of a class without creating it yet, think for example of a login script.

If you use sub classes of the DbClass you won't need to use the database class yourself, but it's always available in case you do want to do stuff manually.

## super class

AuthenticatablesManager is a sub class of the [Singleton](https://github.com/NanoBob/Nano-ORM/wiki/Singleton-class) class,meaning creating a new instance of it will always return the same instance.

## Methods

#### `authenticate(targetClass,authenticationKey,password,callback)`
The `authenticate` method is the only method ever required to be called. The parameters are as follows:

`targetClass` : The target class is the class of which you want to authenticate an instance.

`authenticationKey` : The authenticationKey is the value of the authenticationkey, for more details check the [Authenticatable](https://github.com/NanoBob/Nano-ORM/wiki/Authenticatable-class) class' documentation

`password` : The password to authenticate with

`callback` : The function to call with the result, the function is called with 2 parameters, the first being wether or not the credentials matched, and the second is the instance that was found with the authenticationkey

## Example:

```lua
PlayerManager = inherit(Singleton,"PlayerManager")

function PlayerManager:constructor()
	addCommandHandler("_register",self.register.bind(self))
	addCommandHandler("_login",self.login.bind(self))
end

function PlayerManager:login(source,_,username,password)
	AuthenticatablesManager:authenticate(Player,username,password,self.handleLogin.bind(self,source))
end

function PlayerManager:handleLogin(player,authenticated,instance)
	if authenticated then
		-- user entered valid credentials
		instance:linkElement(player)
	elseif instance then
		-- user entered wrong password, but account exists
	else
		-- user entered wrong username
	end
end
```
( Source code for the Player class used in this example can be found [here](https://github.com/NanoBob/Nano-ORM/blob/e5c8e2600c75c383e6221a4e4cc208f9000c5984/server/resource/classes/Player.lua) )

If there is no account by that name, the parameters the callback is called with are `false,false`

If there is an account by that name, but the password is incorrect, the parameters the callback is called with are `false,instance`.

If there is an account by that name and the password is correct, the parameters the callback is called with are `true,instance`

If you use this for a login system, you could check if the the instance value is set to inform the user of wether the password was incorrect. Or the account didn't exist. You should however not do this and only report to the user that the combination was incorrect, **OR** the account didn't exist, for safety reasons.