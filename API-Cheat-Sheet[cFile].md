> *Handle the file system of the application.*

**Parameter**
* Has no parameter.

***
### Methods
#### `GetInstance`
[static] Get the singleton instance of `cFile` class.

**Parameter**
* Has no parameter.

**Return**

Retrieves the singleton instance of the `cFile` class.

**Example**
```php
use Zuuda\cFile;

$file = cfile::getInstance();
```
***
#### `Instance`
[static] Get the singleton instance of `cFile` class.

**Parameter**
* Has no parameter.

**Return**

Retrieves the singleton of `cFile` instance.

**Example**
```php
use Zuuda\cFile;

$file = cfile::instance();
```
***
#### `Get`
[static] Get the singleton instance of `cFile` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton `cFile` instance.

**Example**
```php
use Zuuda\cFile;

$file = cfile::get();
```
***
#### `IsDir`
[static] Check the given path whether it is a directory or not.

**Parameter**
* `$dir_path:string` - The path to a directory. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\cFile;

$dir = '/media';
$is_dir = cfile::isDir($dir);
```
***
#### `IsEmptyDir`
[static] Check the directory path whether it is a empty directory or not.

**Parameter**
* `$dir_path:string` - The directory path string. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\cFile;

$dir = './media';
$empty = cfile::isEmptyDir($dir);
```
***
#### `OpenDir`
[static] Open the directory.

**Parameter**
* `$dir_path:string` - The directory path string. Required

**Return**

Returns the result of native `opendir` PHP function.

**Example**
```php
use Zuuda\cFile;

$dir = './media'; 
$opened = cfile::opendir($dir);
```
***
#### `ReadDir`
[static] Retrieve the list of directory.

**Parameter**
* `$dir_handle:resource` - The handle of opening a directory. Required

**Return**

Returns the list of directories.

**Example**
```php
use Zuuda\cFile;

$dir = cfile::opendir('./media');
$ls = cfile::readdir($dir);
```
***
#### `CloseDir`
[static] Close the opened directory.

**Parameter**
* `$dir_handle:resource` - The handle of opened directory. Required

**Return**

Returns the result of native `closedir` PHP function.

**Example**
```php
use Zuuda\cFile;

$dir = cfile::opendir('./media');
$rs = cfile::closedir($dir);
```
***
#### `ListFile`
[static] Retrieve all of files in the directory path.

**Parameters**
* `$dir_path:string` - The path string of directory. Required
* `$base:string` - The level for searching. Default value is `0`. It would search all files recursively.

**Return**

The list of files in result array.

**Example**
```php
use Zuuda\cFile;

$ls = cfile::listfile('./media');
```
***
#### `BaseList`
[static] Retrieve the list of files in the directory path.

**Parameter**
* `$dir_path:string` - The directory path string. Required

**Return**

Returns the result array.

**Example**
```php
use Zuuda\cFile;

$ls = cfile::baselist('./media');
```
***
#### `FileList`
[static] Retrieve the list of files in the directory path.

**Parameter**
* `$dir_path:string` - The directory path string. Required

**Return**

Returns the result array.

**Example**
```php
use Zuuda\cFile;

$ls = cfile::filelist('./media');
```
***
#### `LookFile`
[static] Search the file in the given path.

**Parameters**
* `$dir_path:string` - The directory path string. Required
* `$file_name:string` - The name file you need to search for. Required

**Return**

Returns the result array.

**Example**
```php
use Zuuda\cFile;

$ls = cfile::lookfile('./media', 'icon.ico');
```
***
#### `LookDir`
[static] Search the directory in the given path.

**Parameters**
* `$dir_path:string` - The directory path string. Required
* `$file_name:string` - The name of file want to looking for. Optional

**Return**

Returns the result array.

**Example**
```php
use Zuuda\cFile;

$ls = cfile::lookdir('./media');
```
***
#### `RemoveDir`
[static] Remove the directory.

**Parameters**
* `$dir_path:string` - The directory path string. Required
* `$force:boolean` - The flag for force remove a directory. Optional

**Return**

Returns the result of native `rmdir` PHP function.

**Example**
```php
use Zuuda\cFile;

$rs = cfile::removedir("./tmp/uploads");
```
You can force remove a directory by using
```php
use Zuua\cFile;

$rs = cfile::removeDir("/test", true);
```
***
#### `MakeDir`
[static] Make a directory.

**Parameter**
* `$dir_path:string` - The path of directory. Required

**Return**

Returns result of native `mkdir` PHP function.

**Example**
```php
use Zuuda\cFile;

$dir = cfile::makedir('./tmp/media2');
```
***
#### `Remove`
[static] Remove the file path.

**Parameter**
* `$file_path:string` - The path string of file. Required

**Return**

Returns the result of native `unlink` PHP function.

**Example**
```php
use Zuuda\cFile;

cfile::remove('./media/logo.png');
```