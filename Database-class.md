# [Database](https://github.com/NanoBob/Nano-ORM/blob/master/server/framework/classes/Database.lua)

## super class

Database is a sub class of the [Singleton ](https://github.com/NanoBob/Nano-ORM/wiki/Database-class) class,meaning creating a new instance of it will always return the same instance.

The database class is your gateway to the database. Database credentials are stored in the [database's config file](https://github.com/NanoBob/Nano-ORM/wiki/Database-config)

If you use sub classes of the DbClass you won't need to use the database class yourself, but it's always available in case you do want to do stuff manually.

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
