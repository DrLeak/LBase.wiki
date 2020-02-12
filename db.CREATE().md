# create a new database
Typically, an individual database is created for each resource in order not to lose track of the situation.
The "on Resource Start" event is used to create the database.

# code

you'll need to paste this into your server script code.

use it in combination with 'onResourceStart' or whenever else you need it.

`TriggerEvent("LBase:db.CREATE()", resourceName*)`

`resourceName*` can either be a string that bears the name of a valid resource, or can be replaced by GetCurrentResourceName(), insofar as the database of the same script is to be used by retrieving the information.


# example

`
AddEventHandler("onResourceStart", function(resourceName)
	if (GetCurrentResourceName() == resourceName) then
		TriggerEvent("LBase:db.CREATE()", resourceName)
	end
end)
`

