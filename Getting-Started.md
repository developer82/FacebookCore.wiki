The main class that you would need, and that abstract the entire library use is the `FacebookClient` class. To use it, you would need to supply it with your `client_id` and `client_secret` (those could be obtained from your Facebook application in the [Facebook developer portal](https://developers.facebook.com/)).
Initialize the `FacebookClient` in the following way:

    FacebookClient client = new FacebookClient("[your_client_id]", "[your_client_secret]");

_It highly recommended that your do not hard-code your client id and secret - instead keep them in your app configuration file_

The `FacebookClient` abstracts the following APIs:
* App
* Places

## Calling the Facebook APIs

The `FacebookClient` can be used to make make direct calls to the Facebook API using the `GetAsync` method (in fact, all the calls in the library uses the same method to make the calls - when the `FacebookClient` class abstract an API it passes itself as an instance so those call could be made using it).

This is an example how such a call would be made:
```
JObject result = client.GetAsync("/me", "[authntication_token]").Result;
```

_**Note:** In the example the `.Result` is used just as demonstration. This is a completely asynchronous method._

The result you would be getting is just a [www.newtonsoft json](https://www.newtonsoft.com/json) with the result set of your call. When making this call you are in-charge of mapping the result data back. When you would be using the API abstractions in this library it would already be done for you to ready entities.