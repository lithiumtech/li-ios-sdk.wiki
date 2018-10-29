This quick-start guide gets you up and running with the Community iOS SDK.

* [Prerequisites](#prerequisites)
* [Getting app credentials](#getting-app-credentials) 
* [Integrating the SDK into your project](#integrating-the-sdk-into-your-project)
* [Configuring access permissions](#configuring-access-permissions)
* [Initializing the SDK with your credentials](#initializing-the-sdk-with-your-credentials)
* [Starting your project](#starting-your-project)
* [Next steps](#next-steps)

## Prerequisites
Before starting, this guide assumes you have:
* Access to a Lithium Community instance running version 18.4 or later
* A Community user account with the **Manage API Apps**  permissions granted in Community Admin 
* Xcode version 8+ 
* Supports iOS 9 and above

## Getting app credentials 

To communicate with a Community instance, your app needs to have a client ID and secret. Your app will pass these credentials to your Lithium Community when you initialize the SDK, along with a few other details including your Community URL, and your Community tenant ID. You create and manage credentials in **Community Admin > System > API Apps**.

When creating app credentials in Community Admin, you can also configure:

* Which discussion styles to support when using the Community iOS SDK Support UI
* The response limit for messages returned by LiQL queries used with the Support UI components
* Your notification provider and provider settings, if using push notifications. (See [Setting up push notifications](https://github.com/lithiumtech/li-ios-sdk/wiki/Setting-up-push-notifications).)

**Important:** Credentials are environment-specific. We recommend generating app credentials in your stage site during development. To point your app at your production community, generate new credentials on your production Community instance, and then change the credentials in your app.

**To generate credentials:**

1. Go to **Community Admin > System > API Apps**.
1. Click **Create iOS App**.
1. Enter a **Display Name** for your app.
1. Enter the **Authorization Redirect URL**. This is the redirect URL used for API authentication. For an iOS integration, use the reverse of your Community URL, appended with "://oauth2callback". For example, if your community URL is lithium.community.com, the Authorization Redirect URL would be com.lithium.community://oauth2callback.
1. (Optional) By default, Support UI components for both forums and blogs are added when you create the app. If you want to disable either the Forum or Blog discussion styles, uncheck the associated **Enabled Discussion Styles** checkbox.
1. (Optional) If desired, change the default **Response Limit** of items returned from LiQL queries sent by Support UI components. The default is 30 per query. Note that this limit only is reflected in the Support UI views. This setting does not affect results returned by our API Providers.
1. (Optional) If using APNs, select APNS from the  **Push Notification Adapter** drop-down.
1. (Optional) If using APNs, add the:
      1. **Push Notification Key ID** - the APNS_KEY_ID found in the `.p8` file generated from the APNs Auth Key page in your Apple Developer Center
      1. **Push Notification Auth Key** - the string value of APNS_AUTH_KEY in the `.p8` file
      1. **Push Notification Team ID** - Your apple developer TEAM_ID. 
      1. **Push Notification Topic ID** - the bundle ID of your app
1. (Optional) If using Firebase Cloud Messaging, select FIREBASE from the **Push Notification Adapter** drop-down. 
1. (Optional) If using Firebase Cloud Messaging, add your **Push Notification Server Key**.
1. Click **Save**.
    
Your new app appears in the **API Apps** tab. Your credentials, tenant ID, and Community URL are listed next to the app entry. Click **Edit** to edit the app configuration. Click **Delete** to delete your app.
<img src="https://s3-us-west-2.amazonaws.com/lithium-android-sdk/docs/img/apiAppsTab.png" alt="APNs Keys">

## Integrating the SDK into your project
The easiest way to integrate the Community iOS SDK to your project is by using Carthage or CocoaPods. Either option will get you started. Using Carthage requires a few extra steps in XCode.

* [Carthage](#carthage)
* [CocoaPods](#cocoapods)

### Carthage
[Carthage](https://github.com/Carthage/Carthage) is a decentralized dependency manager. To integrate the iOS SDK with Carthage, you'll install it and build a Cartfile – a simple text file that tells Carthage which dependencies to install for your project. The Cartfile states the location and name of the dependency, and optionally, which version of the dependency to use.

You can install Carthage via Homebrew:

```
brew update
brew install carthage
```

Next, create a file called `Cartfile` in the root directory of your project. It will look like this:

```
github "li-ios-sdk" ~> 0.2.0
```

Then, run the following command to install the dependency to checkout and build the `li-ios-sdk` repository:

```
carthage update --platform iOS
```

Open your project in XCode and go to the **Project Navigator**.

In the **General** tab, go to the **Linked Frameworks and Libraries** section. Then, drag and drop the following frameworks from `/<your_project>/Carthage/Build/iOS` on your disk. 

* Alamofire.framework - a networking library
* LiCore.framework - our core framework
* LiUIComponents.framework - our UI components framework (optional)

Open the **Project Navigator Build Phases** tab, and then click the **+** icon. Choose **New Run Script Phase**.

Expand the newly-created **Run Script** entry in the UI.

Specify your shell in the script area with the following contents:

```
/usr/local/bin/carthage copy-frameworks
```

Click the **+** in the **Input Files** area and to add the following file entries:

* $(SRCROOT)/Carthage/Build/iOS/Alamofire.framework
* $(SRCROOT)/Carthage/Build/iOS/LiCore.framework
* $(SRCROOT)/Carthage/Build/iOS/LiUIComponents.framework (Required only if using our UI components.)

Add the corresponding paths to the frameworks above in the **Output Files** section, like this:

* $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/ Alamofire.framework
* $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/ LiCore.framework
* $(BUILT_PRODUCTS_DIR)/$(FRAMEWORKS_FOLDER_PATH)/ LiUIComponents.framework (Required only if using our UI components.)

Continue with [Configuring access permissions](#configuring-access-permissions).

### CocoaPods
[CocoaPods](https://cocoapods.org/) is another dependency manager. CocoaPods requires a less-manual configuration process than Carthage. The Community iOS SDK requires CocoaPods version 1.2.0 or greater.

Install CocoaPods using the following command:

```
$ gem install cocoapods
```

Navigate to the directory that contains your project and creates a new file called `Podfile`. You can do this either with `pod init` or open an existing Podfile and then add `pod 'LiCore'` and `pod 'LiUIComponents'`(optional) to the main loop. Your `Podfile` will look similar to this:

```
use_frameworks!
target '<YOUR_PROJECT_NAME>' do
pod 'LiCore'
pod 'LiUIComponents'
end
```

Next, run this command to install the dependency:

```
$ pod install
```

After your project is integrated with the Community iOS SDK, pull SDK updates using this command:

```
$ pod update
```

Continue with [Configuring access permissions](#configuring-access-permissions).

## Configuring access permissions
Before you can access a user’s private data when using the LiComponents module, you must first ask the user for permission. We strongly recommend adding the following properties to your Information Property List for your app.

Open `Info.plist` for your project.

Click the **+** icon and the following properties and corresponding values for:

* **Privacy** - Photo Library Usage Description
* **Privacy** - Camera Usage Description 

**Note:** Be sure to add a **Value** for each. This is the customer-facing String that displayed to customers asking for their permission for your app to access their devices camera and photo library.

## Initializing the SDK with your credentials

Initialize the SDK by calling the `setup` method on `LiSDKManager`.
`setup` takes in one argument, which is an object of type `LiAppCredentials`.
Create an object of  `LiAppCredentials` using your credentials.

Your entry will look something like this:

```
do {
    let credentials = try LiAppCredentials(clientId: "<your_client_id>", clientSecret: "<your_client_secret>", communityURL: "<your_community_url>", tenantID: "<your_tenant_id>", clientAppName: "<your_app_name>")
    LiSDKManager.setup(credentials: credentials)
} catch LiError.invalidArgument(let errorMessage) {
    print(errorMessage)
} catch {
    print("Error: \(error.localizedDescription)")
}
```

## Starting your project
Click **Run** to build and start your project.

## Next steps
At this point, you're up and running with the Community iOS SDK. From here we recommend:
* Checking out the LithiumExample app bundled with the project to see the SDK and our Support UI in action.
* Reading about our Core SDK and Support UI features:
    * [Setting up push notifications](https://github.com/lithiumtech/li-ios-sdk/wiki)
    * [SDK UI Components](https://github.com/lithiumtech/li-ios-sdk-ui/wiki/Community-iOS-SDK-UI-Overview)
    * [API Providers](https://github.com/lithiumtech/li-ios-sdk-core/wiki/Community-iOS-SDK-API-reference)

If you are new to Lithium Community, take a look at our [Community primer](https://github.com/lithiumtech/li-ios-sdk/wiki/Community-Primer) to learn about key Community API ad platform concepts.
