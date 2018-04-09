# General OOP

General lua OOP concepts and explanation can be found at [lua.org](https://www.lua.org/pil/16.html)

## library functions
The class library included in the repo adds some functions for easily doing stuff like class inheritance, and constructor methods.

#### `getClassFromName(name)`
Allows you to get a class from it's name, the classname is specified by either calling registerClass, with a manually created class, otherwise when calling inherit() the name is automaticly set as well.

#### `registerClass(class,name)`
Registers a class with it's name to later be retrieved by calling `getClassFromName(name)`

#### `inherit(baseClass,name)`
Returns a new class, as a sub class of the baseClass, a detailed explanation of inheritance can be found at [lua.org](https://www.lua.org/pil/16.2.html)


## Function binding

Because of the way lua works using methods of a class can be strange in event handlers and timers, this is where function binding comes in.
Calling a function on an instance of a class in lua is the same as passing the self instance as the first parameter.
```lua
Player = inherit(Object,"Player")

local instance = Player:new()

-- the lines below have the same effect
instance:setPosition(0,0,0)
instance.setPosition(instance,0,0,0)
```
Now the issue with this is you can't simply pass `instance:setPosition` as the function in an eventHandler, as the `:` syntax is only used when calling a method, not when using it as a variable. So if you wanted to pass the setPosition function to an event handler you would have to use function binding. What this does is it's a simple syntax to have a function called with the self parameter passed.
```lua
-- if you weren't using function binding
function Player:constructor(element)
    addEventHandler("onPlayerWasted",element,function(...) self:onWasted(...) end)
end

-- if you were using function binding:
function Player:constructor(element)
    addEventHandler("onPlayerWasted",element, self.onWasted.bind(self) )
end


function Player:onWasted(ammo,killer,weapon,bodypart)
    -- do stuff
end
```

The source code for the bind function can be found [here](https://github.com/NanoBob/Nano-ORM/blob/master/shared/framework/debugMetatables/function.lua)

## More uses for the bind() function
Whilst the bind function is perfect for binding a function to an instance, you can also use it to create a function, which calls a function and adds parameters to it. For example you could create an even handler, and in the function the event handler calls add a couple extra parameters.
```lua
function doStuff(boundParameter,regularParameters)
    outputChatBox(boundParameter) -- outputs 'x'
end
addEventHandler("onPlayerJoin",getRootElement(),doStuff.bind("X"))
```
This can be usefull if you want to pass more arguments to your callback functions than the framework would otherwise pass to it, for example:
```lua
function PlayerManager:constructor()
	addCommandHandler("_login",self.login.bind(self))
end

function PlayerManager:login(source,_,username,password)
	-- we bind the self.handleLogin function not only to the self variable, but also add the command source
	AuthenticatablesManager:authenticate(Player,username,password,self.handleLogin.bind(self,source))
end

function PlayerManager:handleLogin(player,authenticated,instance)
	-- Normally only the authenticated and instance parameters would be passed, any bound values are added before those
	-- the first parameter is the original command source from the login() function.

	if authenticated then
		instance:linkElement(player)
	elseif instance then
		instance:destroy()
	end
end
```