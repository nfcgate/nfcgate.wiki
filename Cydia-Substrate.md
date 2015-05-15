### Install
* Get the cydia substrate app
* Have a device with superuser
* Give `adb` access to superuser permissions (Settings -> Superuser -> Settings -> Access)
* `adb shell`
* `su`
* `mount -o remount,rw /system`
* Start the app
* Give superuser access to the app
* Hit "Link substrate files"

### Problems with Android 4.4 (on Nexus 5)
* After installation the App always tell you to reboot your device to make it active
* After rebooting noting changes
* Install https://play.google.com/store/apps/details?id=com.mrbimc.selinux&hl=de
* Set the SELinux Mode to "Permissive"

### Android Studio integration
* local.properties: ndk.dir=/opt/android-ndk
* Fuer Android 21: 
`cd app/src/main`
`javah -classpath '/opt/android-sdk/platforms/android-21/android.jar:/opt/android-sdk/extras/android/support/v7/appcompat/libs/android-support-v4.jar:/opt/android-sdk/extras/android/support/v7/appcompat/libs/android-support-v7-appcompat.jar:../../build/intermediates/classes/debug' -d jni -force de.seemuh.plumsubstrate.MainActivity`
* siehe: [YouTube Video](https://www.youtube.com/watch?v=okLKfxfbz40)