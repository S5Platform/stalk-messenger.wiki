

### Change package name for Android in React Native

Manually change it in android/app/src/main/java/com/s5messenger/MainActivity.java:
```
package MY.APP.ID;
```

In android/app/src/main/java/com/s5messenger/MainApplication.java:
```
package MY.APP.ID;
```

In android/app/src/main/AndroidManifest.xml:
```
package="MY.APP.ID"
```

And in android/app/build.gradle:
```
applicationId "MY.APP.ID"
```