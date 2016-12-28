## FactionStatistics (Class)

Within the PlayerStatistics class there is a method where you will be able to gather information about your faction:
- GetFactionBasic()
  - Returns
    - Dictionary of members
    - Leader
    - Rank
    - Best Chain
    - Respect
    - Specials

## Example Code
```c#
// My FactionStatistics variable
private FactionStatistics faction;

// My API variable
API api = new API("YourAPIKey");

private void Form1_Load(object sender, EventArgs e)
{
	// New FactionStatistics instance with my own API instance
	faction = new FactionStatistics(ref api);
}

private async void FactionStats()
{
	var factionBasic = await faction.GetFactionBasic();
	Console.WriteLine(factionBasic.BestChain);
}
```