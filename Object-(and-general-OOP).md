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


## function binding

Because of the way lua works using methods of a class can be strange in event handlers and timers, this is where function binding comes in.
Basicly calling a function on an object in lua is the same as passing the self instance as the first parameter.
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

function Player:onWasted(ammo,killer,weapon,bodypart)
    -- do stuff
end

-- if you were using function binding:
function Player:constructor(element)
    addEventHandler("onPlayerWasted",element, self.onWasted.bind(self) )
end
```

The source code for the bind function can be found [here](https://github.com/NanoBob/Nano-ORM/blob/master/shared/framework/debugMetatables/function.lua)

# [Object](https://github.com/NanoBob/Nano-ORM/blob/master/shared/framework/classes/Object.lua) class

The object class does not have a super class. All classes (apart from itself) are sub classes of object.


## Methods

#### `onInherit(newClass)`
The onInherit method is called when the inherit() method is called to create a new sub class of a class. You can use this to modify the new class itself.

#### `new(...)`
The new method creates a new instance of the class, and passes any variables you pass to the new method to the class' constructor method. A different alias for this is calling the class directly.
```lua
Player = inherit(Object,"Player")

-- the two lines below have the same effect
player:new()
Player()
```

#### `destroy()`
The destroy method destroys an existing instance of a class, and calls the class' destructor