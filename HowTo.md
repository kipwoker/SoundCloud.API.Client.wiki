I tried to describe this client close strict to [Soundcloud reference](https://developers.soundcloud.com/docs/api/reference)

Another point - write API which can't provide shoot in your knee.

But anyway you can fork it and change what you want.

**Client is not full right now. I'm still working. You can check out features which I want to implement [here](https://github.com/kipwoker/SoundCloud.API.Client/wiki/Features).**

Simple usage
```c#
ISoundCloudConnector soundCloudConnector = new SoundCloudConnector();
soundCloudClient = soundCloudConnector.DirectConnect("clientId", "clientSecret", "username", "password", enableGZip: true);
var user = soundCloudClient.Users("42").GetUser();
Console.WriteLine(user.Id); //42
```
_Documentation under construction..._