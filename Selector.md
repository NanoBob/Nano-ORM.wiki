# Selector

A selector is a class which builds a query to get instances of a class.

### Example:
```lua
Player:select():where("name",getPlayerName(playerElement)):get(callback)
```
The resulting query of the example would be:

```sql SELECT * FROM `player` WHERE `name` = ?```

The resulting rows will then be used to create instances of the class the `select()` method was called on, in this example the `Player` class. And these would be returned to the callback function as table of the instances.
