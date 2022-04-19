> *An utility for processing the zip files.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieves the instance of `Zipper`.

**Parameters**
* `$path:string` - The path string. Required
* `$flag:number` - The flag of zip mode. Optional

**Return**

Returns the `Zipper` instance.

**The flag constants**
* `Zipper::OVERRIDE` - If archive exists, ignore its current contents so handle it the same way as an empty archive.
* `Zipper::CREATE` - Create the archive if it does not exist.
* `Zipper::RDONLY` - Open archive in read only mode.
* `Zipper::EXCL` - Error if archive already exists.
* `Zipper::CHECKONS` - Perform additional consistency checks on the archive, and error if they fail.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::instance("./test/assets.zip");
```
***
#### `Open`
[static] Retrieves the new `Zipper` isntance.

**Parameters**
* `$path:string` - The path of zip file. Required
* `$flag:number` - The flag of zip mode. Optional

**Return**

Returns the `Zipper` instance.

**The flag constants**
* `Zipper::OVERRIDE` - If archive exists, ignore its current contents so handle it the same way as an empty archive.
* `Zipper::CREATE` - Create the archive if it does not exist.
* `Zipper::RDONLY` - Open archive in read only mode.
* `Zipper::EXCL` - Error if archive already exists.
* `Zipper::CHECKONS` - Perform additional consistency checks on the archive, and error if they fail.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::open("./test/assets.zip");
```
***
#### `AddEmptyDir`
[non-static] Add a new directory.

**Parameter**
* `$path:string` - The new folder name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::open("./test/assett.zip");
if($zip->addEmptyDir("image"))
{
  echo "Create a new directory.";
}
$zip->close();
```
***
#### `AddFile`
[non-static] Adds a file to a ZIP archive from the given path.

**Parameters**
* `$file_path:string` - The file path. Required
* `$local_name:string` - The local name of file. Optional

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::open("./test/assets.zip");
$zip->addFile("path/to/file.txt", "new-name.txt");
$zip->close();
```
***
#### `AddFromString`
[non-static] Add a file by using a string.

**Parameters**
* `$file_name:string` - The file name in archive. Required
* `$content:string` - The data content to be compressed. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::open("./test/assets.zip");
$zip->addFromString("file.txt", "This is new string.");
$zip->close();
```
***
#### `Close`
[non-static] Close the archive.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::open("./test/assets.zip");
$zip->addFile("path/to/file.txt", "new-file.txt");
$zip->close();
```
***
#### `Count`
[non-static] Counts the number of files in the archive.

**Parameter**
* Has no parameter.

**Return**

Returns the number of files in the archive.

**Example**
```php
use Zuuda\Zipper;

$zip = zipper::open("./test/asset.zip");
$count = $zip->count();
$zip->close();

echo $count . " files";
```