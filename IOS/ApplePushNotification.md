# Apple Push Notification

NOTE for this to work you require:
* To be an Admin member of the team (not member)
* To export the certificate (once installed in the key chain from "My Certificates")
* If you use a third party framework: copy it into the folder containing the individual product folders before referencing it.

All notifications use the same API, but there are categories of notifications:

* Local
    * User
* Remote
    * User
    * Silent

User notifications are the popups that apear on the start screen. The user has control over whether they are displayed.
Silent notiifcations are designed to be captured by apps. These do not require the users permission. They can be configured to 
be received when the app is in the background, but the user can disable background refresh. 
Even with background refresh turned off, and notifications turned off,
the app will still receive silent messages when the app is in the foreground.

## Silent notification with the Apple push service

Silent messages look like ( at a minimum)

```json
{"aps":{ "content-available":1 }}
```

Extra data shoould be in a separate object after the `aps` field (or multiple fields at that level):

```json
{"aps":{"content-available":1}, "SimplestExtraData" : "DATA but typically a {}"}
```


### Registration

This is the simplest registration, if required, no other permission checks are required.
The code is added in the `AppDelegate` class.

```swift
    func application(
        _ application: UIApplication, 
        didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?
        ) 
        -> Bool {

        // Override point for customization after application launch.
        
        // the registration can hook up to the UI for user regisrations so make sure it is called on the right thread
        DispatchQueue.main.async(execute: {
                UIApplication.shared.registerForRemoteNotifications()
            }) 
        
        return true
    }
```

The app will now recieve any remote notifications sent to the device for which it is the target.
The app will actually recieve any user notifications too - even if they are turned off. They
wont be displayed but will be available.

### Response to registration

The registration will recieve a token from Apple on successful registration. The results of the registration
will be returned to methods on the `AppDelegate` class:

```swift
    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        let tokenParts = deviceToken.map { data -> String in
            return String(format: "%02.2hhx", data)
        }
        
        let token = tokenParts.joined()
        print("Device Token: \(token)")
    }
    
    func application(_ application: UIApplication,
                     didFailToRegisterForRemoteNotificationsWithError error: Error) {
        print("Failed to register: \(error)")
    }
```

The token printed in this simple example must be sent to the remore server that is going to send the notifications
via Apple, typically in the `_, didRegisterForRemoteNotificationsWithDeviceToken:` method.

### Receiveing Notifications

Notifications are also recieved on a method the `AppDelegate` class:

```swift
//note there is a version application(_:didReceiveRemoteNotification:)  
//that will only be clled in the foreground....
//this override will be called foreground and background

    func application(
        _ application: UIApplication,
        didReceiveRemoteNotification userInfo: [AnyHashable : Any],
        fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void
        ) {
        
        print("Message Received.")
        
        let aps = userInfo["aps"] as! [String: AnyObject]
        
        // 1
        if aps["content-available"] as? Int == 1 {
            // it was a silent message, chek for other content as required.
        }
         else  {
            //it wasn't a silent message....
        }
        
        // You should tell the device about the result of the message
        completionHandler(UIBackgroundFetchResult.newData)
        // or etc.
        //completionHandler(UIBackgroundFetchResult.noData)
    }
``` 

## User Notifications

Basic User notifications do not require code to handle the alert. There are more complex options that can however.
They may off the user optional actions, or pre process the message.

Note that they only pop up if the app is in the background.

**important** User notifications will only get routed to the `AppDelegate` handler if the `"content-available":1`
exists, or the app is in the foreground. If there is no `content-available: 1` and the app is **in the background**,
the notiication banner will appear, and the mesage won't go the the app's `didReceiveRemoteNotification` message handler.

**very important**
So if a user message is displayed on the home screen because the message was a user message, when the user taps on it, the message arrives at the app (!). The upshot of this is that a message with `"content-available":1` and the
user message flags, the messae will be received **TWICE (!)** Once as a content message on the way in and once agian if th user has tapped on the alert.
Suggest the best option is to separate silent and user messages. 

The registration is more complicated, as there is a need to gat the user to agree to notifications, and check the permissions they set:

### Registration

```swift
    func registerForPushNotifications() {
 
         UNUserNotificationCenter.current().requestAuthorization(options: [ .alert, .badge, .sound]) {
            (granted, error) in
            print("Permission granted: \(granted)")
            
            guard granted else { return }
            self.getNotificationSettings()
        }
    }
    
    func getNotificationSettings() {
        UNUserNotificationCenter.current().getNotificationSettings { (settings) in
            print("Notification settings: \(settings)")
            guard settings.authorizationStatus == .authorized else { return }
            DispatchQueue.main.async(execute: {
                UIApplication.shared.registerForRemoteNotifications()
            })
        }
    }
```

In this case we are registering for remote notifications - in which case the `Response to registration` code is required. If there are no silent messages, the `Receiveing Notifications` is not.