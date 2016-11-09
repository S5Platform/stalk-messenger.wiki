**( For developers )**

This tutorial is about how to make stalk-messenger project from scratch.

### Init project
```
react-native init s5messenger
cd s5messenger
```

### Install modules
```
npm install --save redux react-redux redux-logger redux-persist redux-thunk tween-functions moment
npm install --save react-addons-shallow-compare
npm install --save react-native-tab-view
npm install --save react-native-navbar
npm install --save s5platform/Parse-SDK-JS
npm install --save s5platform/react-native-gifted-listview
npm install --save s5platform/react-native-socketio
npm install --save react-native-image-picker
npm install --save react-native-linear-gradient
npm install --save react-native-vector-icons
npm install --save react-native-gifted-chat
npm install --save react-native-push-notification
npm install --save react-native-device-info
npm install --save-dev faker remote-redux-devtools babel-cli
```

### Automatic installation
```
react-native link
```

### Manual Installation

**android/app/build.gradle**
```
dependencies {

    ...

    compile ('com.google.android.gms:play-services-gcm:9.4.0') {
      force = true;
    }
}
```
**android/app/src/main/AndroidManifest.xml**
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.myApp">

    ...

    <!-- react-native-push-notification(https://github.com/zo0r/react-native-push-notification) -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <permission
        android:name="${applicationId}.permission.C2D_MESSAGE"
        android:protectionLevel="signature" />
    <uses-permission android:name="${applicationId}.permission.C2D_MESSAGE" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>

    <!-- react-native-image-picker (https://github.com/marcshilling/react-native-image-picker) -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-feature android:name="android.hardware.camera" android:required="false"/>
    <uses-feature android:name="android.hardware.camera.autofocus" android:required="false"/>

    ...

    <application ....>

        ... 

        <!-- react-native-push-notification(https://github.com/zo0r/react-native-push-notification) -->
        <receiver
            android:name="com.google.android.gms.gcm.GcmReceiver"
            android:exported="true"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <category android:name="${applicationId}" />
            </intent-filter>
        </receiver>

        <receiver android:name="com.dieam.reactnativepushnotification.modules.RNPushNotificationPublisher" />
        <receiver android:name="com.dieam.reactnativepushnotification.modules.RNPushNotificationBootEventReceiver">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
            </intent-filter>
        </receiver>
        <service android:name="com.dieam.reactnativepushnotification.modules.RNPushNotificationRegistrationService"/>
        <service
            android:name="com.dieam.reactnativepushnotification.modules.RNPushNotificationListenerService"
            android:exported="false" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
            </intent-filter>
        </service>

        <!-- 
          react-native-gifted-chat
          add android:windowSoftInputMode="adjustResize" to <activity>
          (https://github.com/FaridSafi/react-native-gifted-chat)
        -->
        <activity
          android:name=".MainActivity"
          android:label="@string/app_name"
          android:windowSoftInputMode="adjustResize"
          android:configChanges="keyboard|keyboardHidden|orientation|screenSize">
      
          ...

```

```gradle
<!-- android/app/build.gradle -->
apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"
```

### Manual Installation (Push Notification) only for IOS
https://github.com/zo0r/react-native-push-notification

See [https://facebook.github.io/react-native/docs/pushnotificationios.html#content](https://facebook.github.io/react-native/docs/pushnotificationios.html#content)

### Manual Installation (SocketIO) only for IOS
https://github.com/S5Platform/react-native-socketio
```
1. Open up your project in xcode and right click the package.
2. Click Add files to 'Your project name'
3. Navigate to /node_modules/react-native-socketio/ios/RNSwiftSocketIO
4. Click 'Add'
5. Click your project in the navigator on the left and go to build settings
6. Search for Objective-C Bridging Header
7. Double click on the empty column
8. Enter ../node_modules/react-native-socketio/ios/RNSwiftSocketIO/SocketBridge.h
9. Search for Header Search Paths
10. Double Click on the column (likely has other search paths in it already)
11. Enter this text at the bottom of the column $(SRCROOT)/../node_modules/react-native-socketio/ios/RNSwiftSocketIO
```
## Build and Run
```
watchman watch-del-all
npm start -- --reset-cache
react-native run-ios
```