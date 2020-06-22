## <img src="https://image.flaticon.com/icons/png/512/61/61120.png" width="20"/>  Android 
### ⚠ Android Q (10) - API 29 or above
Because `file_picker` currently doesn't support scoped storage, you'll need to set `requestLegacyExternalStorage = true` on your `AndroidManifest.xml` file, under `<application>`, just like so:
```
<application
        android:name="your app bundle"
        android:label="your app name"
        android:requestLegacyExternalStorage="true" 
        android:icon="@mipmap/ic_launcher">
  ...
```

**Note:** If your are overriding `onActivityResult` in your **MainActivity**, make sure to call `super.onActivityResult(...)` for unhandled activities. Otherwise picking a file might fail silently.

##  <img src="https://www.pngkit.com/png/detail/773-7731320_png-file-svg-ios-apple-icons.png" width="20"/>  iOS
Since `1.7.0` sub-dependencies, you will need to add `use_frameworks!` to your `<project root>/ios/Podfile`.
```
target 'Runner' do
  use_frameworks!
```

### Optional permissions
Based on the location of the files that you are willing to pick paths, you may need to add some keys to your iOS app's _Info.plist_ file, located in `<project root>/ios/Runner/Info.plist`:

* **_UIBackgroundModes_** with the **_fetch_** and **_remote-notifications_** keys - Required if you'll be using the `FileType.any` or `FileType.custom`. Describe why your app needs to access background taks, such downloading files (from cloud services). This is called _Required background modes_, with the keys _App download content from network_ and _App downloads content in response to push notifications_ respectively in the visual editor (since both methods aren't actually overriden, not adding this property/keys may only display a warning, but shouldn't prevent its correct usage).

  ```
  <key>UIBackgroundModes</key>
  <array>
     <string>fetch</string>
     <string>remote-notification</string>
  </array>
  ```

* **_NSAppleMusicUsageDescription_** - Required if you'll be using the `FileType.audio`. Describe why your app needs permission to access music library. This is called _Privacy - Media Library Usage Description_ in the visual editor.

   ```
   <key>NSAppleMusicUsageDescription</key>
   <string>Explain why your app uses music</string>
   ```


* **_NSPhotoLibraryUsageDescription_** - Required if you'll be using the `FileType.image` or `FileType.video`. Describe why your app needs permission for the photo library. This is called _Privacy - Photo Library Usage Description_ in the visual editor.

   ```
   <key>NSPhotoLibraryUsageDescription</key>
   <string>Explain why your app uses photo library</string>
   ```

**Note:** Any iOS version below 11.0, will require an Apple Developer Program account to enable _CloudKit_ and make it possible to use the document picker (which happens when you select `FileType.all`, `FileType.custom` or any other option with `getMultiFilePath()`). You can read more about it [here]( https://developer.apple.com/library/archive/documentation/DataManagement/Conceptual/CloudKitQuickStart/EnablingiCloudandConfiguringCloudKit/EnablingiCloudandConfiguringCloudKit.html).  

##  <img src="https://cdn.iconscout.com/icon/free/png-512/chrome-37-572954.png" width="20"/>  Web

As of today (12/06/2020) you must be on `beta` channel and have web support enabled:
```
flutter channel beta
flutter doctor -v
flutter config --enable-web
```
After that, you should be fine by adding the dependency to your pubspec.yaml
```
file_picker_web: any
```
And then importing in your project:
```
import 'package:file_picker_web/file_picker_web.dart';
```

Web support relies on [file_picker_platform_interface](https://pub.dev/packages/file_picker_platform_interface) to share features and/or be in sync with Mobile/Desktop implementations, however, there are a few features that are mutual exclusively for each platform, due to its own architecture.

##  <img src="http://cdn.onlinewebfonts.com/svg/img_147249.png" width="20"/>  Desktop (go-flutter)
1. Because go-flutter uses Go, you will need to install Go by following [these steps](https://golang.org/doc/install#install).
2. Then, follow [these instructions](https://github.com/go-flutter-desktop/hover) to install hover on your machine.
3. Now you should have all set to start with your Flutter desktop project, by following [these instructions](https://github.com/go-flutter-desktop/hover#getting-started-with-an-existing-flutter-project) as well. If for some reason the `hover` commands don't work for you, just make sure you haven't missed anything from the setup.
4. Go to your `projectName/go/cmd/options.go` and add the following lines
```
package main

import (
	... other imports ....
	
      file_picker "github.com/miguelpruivo/flutter_file_picker/go"
)

var options = []flutter.Option{
	... other plugins and options ...

	flutter.AddPlugin(&file_picker.FilePickerPlugin{}),
}
```
5. All set, just do `hover run` and you should have your app running on Desktop with FilePicker plugin.