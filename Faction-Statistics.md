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
using System;
using System.Windows.Forms;

// Every class that uses the wrapper should include the TornCityAPISharp namespace
using TornCityAPISharp;

// Use this namespace to access the FactionBasic class referenced below
using TornCityAPISharp.FactionStats;

namespace TornCityAPITestPlayground
{
	public partial class Form1 : Form
	{
		// We create a new wrapper instance and pass it our API key along with
		// the maximum amount of API calls per minute we are allowed
		TornApiWrapper wrapper = new TornApiWrapper("YourAPIKey", 60);

		public Form1()
		{
			InitializeComponent();
		}

		private void timer_UpdateStats_Tick(object sender, EventArgs e)
		{
			GetFactionName();
		}

		private async void GetFactionName()
		{
			// We use our wrapper to access the GetFromFactionApi method.
			// We have a return class called FactionBasics and within parentheses we pass a blank string to get information
			// about our own faction
			var faction = await wrapper.GetFromFactionApi<FactionBasic>("");

			// We then print the name of the faction to the console
			// Prints: 'The Watchers'
			Console.WriteLine(faction.Name);
		}
	}
}
```