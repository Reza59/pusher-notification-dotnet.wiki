Welcome to the pusher-notification-dotnet wiki!

With this simple c# class library, you can call pusher push notification rest api method easily. 
There is a simple method named Notify, which enables you to supply parameters and call method.

You can specify notification data as a string as first argument and then specify target interest as second argument.

            var PusehrAppId = "app_id";
            var PusehrAppKey = "app_key";
            var PusehrAppSecret = "app_secret";

You should specify your app configuration in body of the method.
This is a very simple method as a wrapper to call 
'https://nativepush-cluster1.pusher.com/server_api/v1/apps/:app_id/notifications' rest api
