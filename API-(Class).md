## API (Class)

### The API class is a vital part of the wrapper. 

Within the class there are 2 main properties to be aware of.
- ApiKey
  - Get/Set
- ApiCallCount
  - Get/Set

When you develop and application using the Torn City API you must have an API key, we expect developers to ask their players for this information so that we can keep track of it during use.

## Example Code
```c#
// Initialize a new instance of the API class and pass it the desired API key
API api = new API("UsersAPIKeyHere");

private void DisplayAPICallCount()
{
	// Use your instance of API to ask for the current call count
	// (Resets every 60 seconds)
	Console.WriteLine(api.ApiCallCount);
}
```