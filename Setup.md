## <img src="https://upload.wikimedia.org/wikipedia/commons/d/d7/Android_robot.svg" width="20"/>  Android 
All set, you should be ready to go as long as you concede runtime permissions (included with the plugin)!

Also lately, since Android 11 compatibility was added, you may want to make sure that you're using one of the [compatible gradle](https://github.com/miguelpruivo/flutter_file_picker/wiki/Troubleshooting#-issue) versions or else you may encounter build issues such as `<query>` tag not being recognized.

**Note:** If your are overriding `onActivityResult` in your **MainActivity**, make sure to call `super.onActivityResult(...)` for unhandled activities. Otherwise picking a file might fail silently.


##  <img src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Apple_logo_black.svg" width="20"/>  iOS
Since `1.7.0` sub-dependencies, you will need to add `use_frameworks!` to your `<project root>/ios/Podfile`.
```
target 'Runner' do
  use_frameworks!
```

> ✅ **Now supports both CocoaPods and Swift Package Manager (SPM)** for dependency management.

### Optional permissions
You can prevent the need for certain permissions by excluding compilation of Media, Audio or Documents picker respectively.
This is achieved by including in the file `<project root>/ios/Podfile` the line 
`Pod::PICKER_MEDIA = false, resp. Pod::PICKER_AUDIO = false, resp. Pod::PICKER_DOCUMENT = false` before the line target `'Runner' do`.

(If you do use a file picker that is included an error will be logged and no dialog is shown.)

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

* **_UISupportsDocumentBrowser_** - Required if you'll want to write directly on directories. This way iOS creates an app folder for the app and the user can create and pick directories within the folder and the app has the permission to write here.

   ```
   <key>UISupportsDocumentBrowser</key>
   <true/>
   ```

* **_LSSupportsOpeningDocumentsInPlace_** - Required if you'll want to open the original file instead of caching it (when using `FileType.all`).

   ```
   <key>LSSupportsOpeningDocumentsInPlace</key>
   <true/>
   ```

* **_NSPhotoLibraryUsageDescription_** - Required if you'll be using the `FileType.image` or `FileType.video`. Describe why your app needs permission for the photo library. This is called _Privacy - Photo Library Usage Description_ in the visual editor.

   ```
   <key>NSPhotoLibraryUsageDescription</key>
   <string>Explain why your app uses photo library</string>
   ```

**Note:** Any iOS version below 11.0, will require an Apple Developer Program account to enable _CloudKit_ and make it possible to use the document picker (which happens when you select `FileType.all`, `FileType.custom` or any other option with `getMultiFilePath()`). You can read more about it [here]( https://developer.apple.com/library/archive/documentation/DataManagement/Conceptual/CloudKitQuickStart/EnablingiCloudandConfiguringCloudKit/EnablingiCloudandConfiguringCloudKit.html).  

##  <img src="https://cdn.iconscout.com/icon/free/png-512/chrome-37-572954.png" width="20"/>  Web

You are good to go as long as you are on `Flutter 2.0` or above.

##  <img src="http://cdn.onlinewebfonts.com/svg/img_147249.png" width="20"/>  Desktop

This package supports all desktop platforms (Linux, macOS, and Windows) since version `v4.0.0`. This new implementation is written entirely in Dart. It replaces the old implementation which was written in Go and required go-flutter.
To use this package on macOS, Linux, or Windows, you must enable desktop platform development in your application, depending on which operating system you want to support:
```
$ flutter config --enable-windows-desktop
$ flutter config --enable-macos-desktop
$ flutter config --enable-linux-desktop
```

## <img src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Apple_logo_black.svg" width="20"/>  MacOS

> ✅ **Now supports both CocoaPods and Swift Package Manager (SPM)** for dependency management.

To enable file access on macOS, you must configure the appropriate entitlements depending on the operations your app will perform. These entitlements should be added to both:

- macos/Runner/DebugProfile.entitlements
- macos/Runner/Release.entitlements

### Entitlements for File Access
Depending on whether your app needs read-only or read/write access to user-selected files, include one of the following keys:

- Read-only access:

```xml
<key>com.apple.security.files.user-selected.read-only</key>
<true/>
```

- Read and write access:

```xml
<key>com.apple.security.files.user-selected.read-write</key>
<true/>
```

These entitlements allow the app to access files selected by the user through the system file picker, either for reading or for both reading and writing.

Alternatively, other way to do this is using Xcode:

![image](https://github.com/user-attachments/assets/921cc8dd-8fa1-41f0-a924-8aa49d4d3cf5)

