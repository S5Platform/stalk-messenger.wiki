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
```xml
<!-- file: android/app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.myApp">

    <uses-permission android:name="android.permission.INTERNET" />

    <!--
      react-native-image-picker
      (https://github.com/marcshilling/react-native-image-picker)
    -->
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-feature android:name="android.hardware.camera" android:required="false"/>
    <uses-feature android:name="android.hardware.camera.autofocus" android:required="false"/>

    ...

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

### Manual Installation (Push Notification)
https://github.com/zo0r/react-native-push-notification

### Manual Installation (SocketIO)
https://github.com/S5Platform/react-native-socketio
```
Open up your project in xcode and right click the package.
Click Add files to 'Your project name'
Navigate to /node_modules/react-native-socketio/ios/RNSwiftSocketIO
Click 'Add'
Click your project in the navigator on the left and go to build settings
Search for Objective-C Bridging Header
Double click on the empty column
Enter ../node_modules/react-native-socketio/ios/RNSwiftSocketIO/SocketBridge.h
Search for Header Search Paths
Double Click on the column (likely has other search paths in it already)
Enter this text at the bottom of the column $(SRCROOT)/../node_modules/react-native-socketio/ios/RNSwiftSocketIO
```
## Build and Run
```
watchman watch-del-all
npm start -- --reset-cache
react-native run-ios
```