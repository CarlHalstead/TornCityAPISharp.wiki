## PlayerStatistics (Class)

Within the PlayerStatistics class there are 2 methods which you will be using to gather information about the player:
- GetPlayerEvents()
- GetPlayerBasic()

## Example Code
```
private async void PlayerEvents()
{
	// Get the players events. (Returns a dictionary of type long and event)
	var playerEvents = await player.GetPlayerEvents();
	
	// For each key in the dictionary, print the EventText to the console
	foreach (KeyValuePair<long, Event> key in playerEvents.events)
		Console.WriteLine(key.Value.EventText);
}
```