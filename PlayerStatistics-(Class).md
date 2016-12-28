## PlayerStatistics (Class)

Within the PlayerStatistics class there are 2 methods which you will be using to gather information about the player:
- GetPlayerEvents()
  - Returns
    - Dictionary of events
- GetPlayerBasic()
  - Returns a Class which includes info such as:
    - Life (Current, Maximum, Increment)
    - ID
    - Gender
    - Level
    - Age
    - Karma
    - Job

## Example Code
```c#
// My PlayerStatistics variable
private PlayerStatistics player;

// My API variable
API api = new API("YourAPIKey");

private void Form1_Load(object sender, EventArgs e)
{
	// Create a new instance and pass it our instance of our API class
	player = new PlayerStatistics(ref api);
}

private async void PlayerEvents()
{
	// Get the players events. (Returns a dictionary of type long and event)
	var playerEvents = await player.GetPlayerEvents();
	
	// For each key in the dictionary, print the EventText to the console
	foreach (KeyValuePair<long, Event> key in playerEvents.events)
		Console.WriteLine(key.Value.EventText);

	// Example of my event
	// You came <b>1st</b> in the Underdog race and have received 3 racing points! Your best lap was 02:00:47. <a href=http://www.torn.com/loader.php?sid=racing>Click here to join a new race.</a>
}
```