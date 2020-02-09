# create Listener Event

the listener Event hears on the db.GET() Event. 
To keep everything clear, the event sends the resourceName*.

# code

RegisterServerEvent("LBase:db.listen()")
AddEventHandler("LBase:db.listen()", function(resourceName, result)
 	if (GetCurrentResourceName() == resourceName) then
		--result can be printed, used for whatever
 	end
end)

