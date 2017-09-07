# [InstanceVariable](https://github.com/NanoBob/Nano-ORM/blob/master/server/framework/classes/InstanceVariable.lua)

The InstanceVariable class is a class only used by any sub class of the [DbClass class](https://github.com/NanoBob/Nano-ORM/wiki/DbClass-class) in order to save the changed values of the database fields. This is used to optimize the SQL queries where values which haven't changed won't be added to the update queries. Typically you will not need to do anything with this class.

## super class

InstanceVariable is a sub class of the [Object](https://github.com/NanoBob/Nano-ORM/wiki/Object-class) class