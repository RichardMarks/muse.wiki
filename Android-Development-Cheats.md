### Connection

View connected devices

`adb devices`

### Testing

Install APK to device

`adb install path/to/apk`

Uninstall from device

`adb uninstall packagename` where `packagename` is like `com.companyname.appname`



### Logging

Clear the logs and exit

`adb logcat -c`

View the crash log

`adb logcat -b crash`

View react native logs

`adb logcat -v brief -s ReactNative:V ReactNativeJS:V`

