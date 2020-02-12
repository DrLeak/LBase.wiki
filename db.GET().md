# get from database

The command db.GET() is the new 'SELECT FROM', which is used to read the value behind the variable you want to get.
the value can be a string a number or a table.

# code

`TriggerEvent("LBase:db.GET()", resourceName*, field)`

`resourceName*` can either be a string that bears the name of a valid resource, or can be replaced by GetCurrentResourceName(), insofar as the database of the same script is to be used by retrieving the information.

`field` is the var, that was used to add a new table with a value.

# example

`TriggerEvent("LBase:db.GET()", GetCurrentResourceName(), "identifications")`

or

`TriggerEvent("LBase:db.GET()", "valid resourcename", "owned_vehicles")`
etc.

# attention

db.GET() cannot return the value that you request. You need for this a 'Listener' Event.
So how do I listen on the db.GET() event? --> [db.LISTEN()](https://github.com/DrLeak/LBase/wiki/db.LISTEN())