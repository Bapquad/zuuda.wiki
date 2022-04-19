> *An utility for reading the zip files.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Open`
[static] Open the path of zip file.

**Parameter**
* `$path:string` - The path of zip file. Required

**Return**

Returns the `ZipReader` instance, or `FALSE` on failure.

**Example**
```php
use Zuuda\ZipReader as Zip;

$file = zip::open("./test/assets.zip");
```
***
#### `Instance`
[non-static] Create new `ZipReader` instance.

**Parameter**
* `$path:string` - The string path of zip file. Required

**Return**

Returns the new `ZipReader` instance.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::instance("./test/assets.zip");
```
***
#### `Close`
[non-static] Close the zip file.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::instance("./test/assets.zip");

// Close the zip
$zip->close();
```
***
#### `EntryOpen`
[non-static] Read the next entry.

**Parameter**
* Has no parameter.

**Return**

Returns the `ZipReader` instance.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::instance("./test/assets.zip");
$zip->entryOpen();
$zip->close();
```
***
#### `EntryNext`
[non-static] Read next entry.

**Parameter**
* Has no parameter.

**Return**

Returns the `ZipReader` instance.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::instance("./test/assets.zip");
$zip->entryNext();
$zip->close();
```
***
#### `OpenEntry`
[non-static] Open zip entry.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$content = $zip->readEntry();
$zip->closeEntry();
$zip->close();

echo $content;
```
***
#### `ReadEntry`
[non-static] Read content zip entry.

**Parameter**
* `$length:number` - The length of content. Default value is `1024`

**Return**

Returns the content of zip entry.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$content = $zip->readEntry();
$zip->closeEntry();
$zip->close();

echo $content;
```
***
#### `CloseEntry`
[non-static] Close the zip entry.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$content = $zip->readEntry();
$zip->closeEntry();
$zip->close();

echo $content;
```
***
#### `EntryContent`
[non-static] Read the content of entry.

**Parameter**
* `$length:number` - The length of content. Optional

**Return**

Returns the content of entry.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$content = $zip->entryContent();

echo $content;
```
***
#### `EntryIsDir`
[non-static] Check the entry whether it is a directory or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$isDir = $zip->entryIsDir();
$zip->closeEntry();
$zip->close();
```
***
#### `EntryIsFile`
[non-static] Checks the entry whether it is a file or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$isFile = $zip->entryIsFile();
$zip->closeEntry();
$zip->close();
```
***
#### `EntryName`
[non-static] Retrieves the name of entry.

**Parameter**
* Has no parameter.

**Return**

Returns the name of entry.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$name = $zip->entryName();
$zip->closeEntry();
$zip->close();

echo $name;
```
***
#### `EntrySize`
[non-static] Retrieves the size of entry.

**Parameter**
* Has no parameter.

**Return**

Returns the size of entry.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$size = $zip->entrySize();
$zip->closeEntry();
$zip->close();

echo $size;
```
***
#### `EntryZipMethod`
[non-static] Get zip-method of entry.

**Parameter**
* Has no parameter.

**Return**

Returns the string is present the zip-method.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$method = $zip->entryZipMethod();
$zip->closeEntry();
$zip->close();

echo $name;
```
***
#### `EntryZipSize`
[non-static] Retrieves the size of compressed-entry.

**Parameter**
* Has no parameter.

**Return**

Returns the size of compressed entry.

**Example**
```php
use Zuuda\ZipReader as Zip;

$zip = zip::open("./test/assets.zip");
$zip->openEntry();
$size = $zip->entryZipSize();
$zip->closeEntry();
$zip->close();

echo $size;
```