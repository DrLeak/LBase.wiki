# create a new database
Typically, an individual database is created for each resource in order not to lose track of the situation.
The "on Resource Start" event is used to create the database.

# code

you'll need to paste this into your server script code.

use it in combination with 'onResourceStart' or whenever else you need it.

> TriggerEvent("LBase:db.create()", resourceName)

# example

`
AddEventHandler("onResourceStart", function(resourceName)
	if (GetCurrentResourceName() == resourceName) then
		TriggerEvent("LBase:db.create()", resourceName)
	end
end)
`

