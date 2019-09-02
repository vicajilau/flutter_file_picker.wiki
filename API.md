## Filters
All the paths can be filtered using one of the following **enumerations**:

| Filter       |            Description               |
|--------------|--------------------------------------|
|`FileType.ANY`|Will let you pick all available files.|
|`FileType.CUSTOM`|Will let you pick a single path for the extension matching the `fileExtension` provided.|
|`FileType.IMAGE`| Will let you pick a single image file. Opens gallery on iOS.|
|`FileType.VIDEO` | WIll let you pick a single video file. Opens gallery on iOS.|
|`FileType.AUDIO` | Will let you pick a single audio file. Opens music on iOS. Note that DRM protected files won't provide a path, `null` will be returned instead. |

## Methods
#### `FilePicker.getFilePath()`

Will let you pick a **single** file. This receives two optional parameters: the `fileType` for specifying the type of the picker and a `fileExtension` parameter to filter selectable files.

#### Usage example

```
String filePath;

// Will let you pick one file path, from all extensions
filePath = await FilePicker.getFilePath(type: FileType.ANY);

// Will filter and only let you pick files with svg extension
filePath = await FilePicker.getFilePath(type: FileType.CUSTOM, fileExtension: 'svg'); 
```
***
#### `FilePicker.getMultiFilePath()`

Will let you select **multiple** files and retrieve its path at once. Optionally you can provide a `fileExtension` parameter to filter the allowed selectable files.
Will return a `Map<String,String>` with the files name (`key`) and corresponding path (`value`) of all selected files. 
Picking multiple paths from iOS gallery (image and video) aren't currently supported. 

#### Usage example

```
Map<String,String> filesPaths;

// Will let you pick multiple files of any format at once
filePaths = await FilePicker.getMultiFilePath();

// Will let you pick multiple pdf files at once
filePaths = await FilePicker.getMultiFilePath(fileExtension: 'pdf');

// Will let you pick multiple image files at once
filePaths = await FilePicker.getMultiFilePath(type: FileType.IMAGE); 

List<String> allNames = filePaths.keys; // List of all file names
List<String> allPaths = filePaths.values; // List of all paths
String someFilePath = filePaths['fileName']; // Access a file path directly by its name (matching a key)
```
***
#### `FilePicker.getFile()`
A helper method that wraps your single file path pick into a `File`.

#### Usage example
```
// Will return a File object directly from the selected file
File file = await FilePicker.getFile(type: FileType.ANY);
```
***
#### `FilePicker.getMultiFile()`
Similar to the last, it's a helper method that wraps all the picked files, into a `List<File>` so they are ready to use. Have in mind, that using `getMultiPath` will give you a `Map<String,String>` containing a k,v pair of the file name and path respectively while with this, you'll have only the `File`.

#### Usage example
```
// Will return a List<File> object directly from the selected files
List<File> files = await FilePicker.getMultiFile(type: FileType.ANY);
```