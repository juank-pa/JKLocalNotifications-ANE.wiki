Versions not mentioned here do not have breaking or important changes and thus do not need any steps to migrate.

# In develop
* [Upcoming]

# v1.3.0
* To add support for the new sound management system you need to add the following provider to the Android `manifestAdditions` `application` tag of your application XML file:
  ```xml
  <provider
    android:name="com.juankpro.ane.localnotif.NotificationSoundProvider"
    android:authorities="<package_name>.notification_sound_provider"
    android:enabled="true"
    android:exported="true"/>
  ```
  Replace `<package_name>` with your application package/namespace e.g. `com.company_name.app_name`.
* Remove the following tag from your application XML file `manifestAdditions` tag:
  ```xml
  <service android:name="com.juankpro.ane.localnotif.util.PlayAudio"/>
  ```

# v1.2.0
* Custom background actions are now fully supported on Android. But to enable support, the application XML must update the application class in the `manifestAdditions` section. Not doing it will simply make the app to behave as before. See [v1.1.0 notes](#v110)
  ```xml
  <application android:name="com.juankpro.ane.localnotif.Application">
  ```
* Because of the full support for background actions on Android, the `LocalNotifierSubscribeOptions.allowAndroidBackgroundNotificationActions` property is deprecated and no longer needed. Background actions will always be enabled regardless this property value, so you can remove it safely.

# v1.1.0
There are some changes needed for the new features to work but not performing them will make apps to gracefully fallback to legacy behavior, so they are not breaking changes:

* Previously custom notification sounds were only supported on iOS but this version introduces support on Android as well. If you were using iOS only supported audio formats e.g. CAF then you need to port these sounds to WAV as is the only common format supported by Android and iOS notifications. MP3 files are supported on iOS but not for notifications. If the format is not changed the audio will simply not play on Android.
* Application XML must add a service to the Android `manifestAdditions` section to support custom sounds. This is only needed if using custom sounds. Failing to add this service will fail silently by not playing any sounds. See provided samples.
  ```xml
  <service android:name="com.juankpro.ane.localnotif.util.PlayAudio"/>
  ```
* Application XML must add a receiver to the Android `manifestAdditions` section to support text input custom notification actions. This is optional if the text input actions are not used. See provided samples.
  ```xml
  <receiver android:name="com.juankpro.ane.localnotif.TextInputActionIntentService" />
  ```
* Custom background actions are not fully supported on Android (app always opens in the foreground when it was completely closed) and thus they are not enabled by default. To enable them on Android in spite of this condition you must set `LocalNotifierSubscribeOptions.allowAndroidBackgroundNotificationActions` to `true` on subscription. Setting this property is optional.
