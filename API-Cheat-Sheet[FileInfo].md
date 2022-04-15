> *Handle the information of the files.*

**Parameters**
* `$file_path:string` - The file path. Optional
* `$absolute_path:boolean` - Use absolute path. Optional

**Return**

Returns the `FileInfo` instance.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
var_dump($file);
```
***
### Methods
#### `GetRealPath`
[non-static] Retrieve the real path of file.

**Parameter**
* Has no parameter.

**Return**

Returns the real file path string.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->getRealPath();
```
***
#### `GetPath`
[non-static] Retrieve the file path.

**Parameter**
* Has no parameter.

**Return**

Returns the file path string.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->getPath();
```
***
#### `SetRealPath`
[non-static] Set the new real path.

**Parameter**
* `$path:string` - The new file path. Required

**Return**

Returns the `FileInfo` instance.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$file->setRealPath('./media/video.jpg');
```
***
#### `SetPath`
[non-static] Set the new file path.

**Parameter**
* `$path:string` - The new file path. Required

**Return**

Returns the `FileInfo` Instance.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$file->setPath('./media/video.jpg');
```
***
#### `Exist`
[non-static] Check the file whether it is existed or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
if($file->exist()) 
{
  echo "File had existed";
}
```
***
#### `Name`
[non-static] Retrieve the name of file.

**Parameter**
* Has no parameter.

**Return**

Returns the name of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$name = $file->name();
echo $name;
```
***
#### `Extension`
[non-static] Retrieve the extension of file.

**Parameter**
* Has no parameter.

**Return**

Returns the string present the extension of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->extension();
```
***
#### `Basename`
[non-static] Retrieve the base name of file.

**Parameter**
* Has no parameter.

**Return**

Returns the string is present the base name of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->basename();
```
***
#### `File`
[non-static] Retrieve the mimetype of file.

**Parameter**
* Has no parameter.

**Return**

Returns the mimetype of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$type = $file->file();
echo $type;
```
***
#### `BufferInfo`
[non-static] Retrieve the buffer info of file.

**Parameter**
* Has no parameter.

**Return**

Returns the buffer info of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$buffer_info = $file->bufferinfo();
```
***
#### `Size`
[non-static] Retrieve the size of file.

**Parameter**
* Has no parameter.

**Return**

Returns the number of size of the file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->size();
```
***
#### `MimeType`
[non-static] Retrieve the mimetype of file.

**Parameter**
* Has no parameter.

**Return**

Returns the mimetype of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->mimeType();
```
***
#### `Mime`
[non-static] Retrieve the mimetype of file.

**Parameter**
* Has no parameter.

**Return**

Returns the mimetype of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->mime();
```
***
#### `Type`
[non-static] Retrieve the mimetype of file.

**Parameter**
* Has no parameter.

**Return**

Returns the mimetype of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FIleInfo('./media/photo.jpg');
echo $file->type();
```
***
#### `ContentType`
[non-static] Retrieve the mimetype of file.

**Parameter**
* Has no parameter.

**Return**

Returns the mimetype of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->contentType(); 
```
***
#### `Dirname`
[non-static] Retrieve the name of directory contains file.

**Parameter**
* `$level:number` - The level of directory relative with the path of the file. Optional

**Return**

Returns the name of directory.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$file->dirname();
```
***
#### `Parent`
[non-static] Retrieve the name of directory contains file.

**Parameter**
* `$level:number` - The level of the directory relative with the file path. Optional

**Return**

Returns the directory contains file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->dirname();
```
***
#### `FreeSpace`
[non-static] Retrieve the freespace of disk.

**Parameter**
* `$directory:string` - The disk want to get free space. Required

**Return**

Returns the freespace of disk.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo;
echo $file->freespace("D:");
```
***
#### `DiskSpace`
[non-static] Retrieve the disk space.

**Parameter**
* `$directory:string` - The directory want to show disk space. Required

**Return**

Returns the total of space of disk.

**Example**
```php
use Zuuda\FileInfo;

$info = new FileInfo;
echo $info->diskSpace("D:");
```
***
#### `TotalSpace`
[non-static] Retrieve the total of space of disk.

**Parameter**
* `$directory:string` - The directory want to view disk space. Required

**Return**

Returns the total space of disk.

**Example**
```php
use Zuuda\FileInfo;

$info = new FileInfo;
echo $info->totalSpace("D:");
```
***
#### `AccessedTime`
[non-static] Retrieve the last access time of file.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the last access time of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->accessedTime();
```
***
#### `CreatedTime`
[non-static] Retrieve the created time of file.

**Parameter**
* Has no parameter.

**Return**

Returns the number present the created time of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->createdTime();
```
***
#### `ModifiedTime`
[non-static] Retrieve the modification time of file.

**Parameter**
* Has no parameter.

**Return**

Returns a UNIX timestamp present the modification of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->modifiedTime();
```
***
#### `Group`
[non-static] Retrieve the group of files.

**Parameter**
* Has no parameter.

**Return**

Returns the group of files.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->group();
```
***
#### `Owner`
[non-static] Retrieve the owner of file.

**Parameter**
* Has no parameter.

**Return**

Returns the owner of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->owner();
```
***
#### `Permission`
[non-static] Retrieve the permission of file.

**Parameter**
* Has no parameter.

**Return**

Returns the permission of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
echo $file->permission();
```
***
#### `Content`
[non-static] Retrieve the content of file.

**Parameter**
* Has no parameter.

**Return**

Returns the content of file.

**Example**
```php
use Zuuda\FileInfo;

$file = new FileInfo('./media/photo.jpg');
$file->content();
```