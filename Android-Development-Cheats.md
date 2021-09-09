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

### Screenshots

To take a screenshot of whatever is on the device screen and save it to your working directory as `screenshot.png`

`adb shell screencap /sdcard/screenshot.png && adb pull /sdcard/screenshot.png .`

### Extracting information from AAB using bundletool

+ Get [bundletool](https://github.com/google/bundletool/releases)
+ Put the `bundletool-all-X.Y.Z.jar` file somewhere on your path or somewhere convenient

```
java -jar bundletool-all-X.Y.Z.jar dump manifest --bundle app-release.aab --xpath /manifest/@android:versionCode
```

### Extracting APKs from AAB using bundletool

```
java -jar bundletool-all-X.Y.Z.jar build-apks --bundle app-release.aab --output ./app.apks --ks upload-key.keystore --ks-key-alias key-alias
Enter keystore password: 

jar xf app.apks
```

The `splits` directory will contain all of the APK files that are in the AAB.

