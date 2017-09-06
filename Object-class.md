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