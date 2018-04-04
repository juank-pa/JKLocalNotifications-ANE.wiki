Versions not mentioned here do not have breaking changes and thus do not need any steps to migrate.

# Unreleased

# v1.2.0

# v1.1.0
* Previously custom notification sounds were only supported on iOS but this version introduces support on Android as well. If you were using iOS only supported audio formats e.g. CAF then you need to port these sounds to WAV as is the only common format supported by Android and iOS notifications. MP3 files are supported on iOS but not for notifications.
* Application XML must add a service to the Android `manifestAdditions` section to support custom sounds. See provided samples.
  ```xml
  <service android:name="com.juankpro.ane.localnotif.util.PlayAudio"/>
  ```
* Application XML must add a receiver to the Android `manifestAdditions` section to support text input custom notification actions. See provided samples.
  ```xml
  <receiver android:name="com.juankpro.ane.localnotif.TextInputActionIntentService" />
  ```
* Custom background actions are not fully supported on Android (app always opens in the foreground when it was completely closed) and thus they are not enabled by default in this OS. To enable them on Android in spite of this condition you must set `LocalNotifierSubscribeOptions.allowAndroidBackgroundNotificationActions` to `true` on subscription.
