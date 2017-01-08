# Installing
Use Nuget to install this wrapper:

Install-Package TornCityAPISharp


# Calling the api

Here is an example of calling the user api:
```c#
            TornApiWrapper wrapper = new TornApiWrapper(apiKey, 50);
            var test = await wrapper.GetFromUserApi<UserAttacks>("");
```

The response will be the object containing whatever method you called.