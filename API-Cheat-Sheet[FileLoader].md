> *Handle the loader of file.*

**Parameter**
* `$file_name:string` - The file path. Required
* `$absolute_path:string` - The file path whether is absolute path. Default value is `false`

**Return**

Returns the `FileLoader` instance.

**Example**
```php
use Zuuda\FileLoader;

$loader = new FileLoader('./media/photo.jpg');
var_dump($loader);
```
***
### Methods
#### `Copy`
[non-static] Copy the file to destination file.

**Parameter**
* `$dest_str:string` - The destination file want to copy. Required

**Return**

Returns the native `copy` PHP function.

**Example**
```php
use Zuuda\FileLoader;

$loader = new FileLoader('./media/photo.jpg'); 
$loader->copy('./media/image.jpg');
```
***
#### `Move`
[non-static] Move the file to destination path.

**Parameter**
* `$file_path:string` - The file path. Required
* `$absolute:boolean` - The flag specifies absolute path. Default value is `false`

**Return**

Returns the path of the new file.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
$file->move('./media/image.jpg');
```
***
#### `Load`
[non-static] Load the file content.

**Parameter**
* Has no parameter.

**Return**

Returns the result of native `file_get_contents` PHP function.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
$file_content = $file->load();
```
***
#### `Save`
[non-static] Save the data to file content.

**Parameter**
* `$data:any` - The data want to save into file content. Required

**Return**

Returns the result of native `file_put_contents` PHP function.

**Example**
```php
use Zuuda\FileLoader;

$data = "This is an example text.";
$file = new FileLoader('./media/photo.jpg');
$file->save($data);
```
***
#### `Delete`
[non-static] Delete the file.

**Parameter**
* Has no parameter.

**Return**

Returns the `FileLoader` instance.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
$file->delete();
```
***
#### `Rename`
[non-static] Rename the file.

**Parameter**
* `$new_name:string` - The new name of the file. Required

**Return**

Returns the string is present the new name.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
$file->rename('./media/image.jpg');
```
***
#### `Eof`
[non-static] Return end of file.

**Parameter**
* Has no parameter.

**Return**

Returns the result of native `feof` PHP function.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
$file->eof();
```
***
#### `Flush`
[non-static] Flush the output to a file.

**Parameter**
* Has no parameter.

**Return**

Returns the `FileLoader` instance.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
...
$file->flush();
```
***
#### `GetC`
[non-static] Get the character.

**Parameter**
* Has no parameter.

**Return**

Returns the string of character, or the `false` on EOF.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/photo.jpg');
...
$char = $file->getc();
echo $char;
```
***
#### `GetA`
[non-static] Get the line and parse for CSV fields.

**Parameter**
* `$delimiter:string` - The delimiter of the line. Default value is comma (`,`)

**Return**

Returns data array of field list.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/database.csv');
$data = $file->geta();
print_r($data);
```
***
#### `GetS`
[non-static] Get the line from file.

**Parameter**
* Has no parameter.

**Return**

Returns the string of line, If there is no more data to read, the `false` is returned.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/sample.txt');
$data = $file->gets();
echo $data;
```
***
#### `GetL`
[non-static] Get the line and strip html tag.

**Parameter**
* Has no parameter.

**Return**

Returns the string with HTML, and PHP code is stripped.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/index.php');
$line = $file->getl();
echo $line;
```
***
#### `Open`
[non-static] Open the file path.

**Parameter**
* `$mode:string` - The mode of opening. Default value is `"r"`

**Return**

Returns the `FileLoader` instance.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/database.csv');
$file = $file->open();
```
***
#### `PutA`
[non-static] Put array format line.

**Parameters**
* `$delimiter:string` - The delimiter of the format line. Default value is comma `(,)`
* `$data:array` - The data of the line. Required

**Return**

Returns the `FileLoader` instance.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/database.csv');
$data = array(
  'name' => "John Paul", 
  'age' => 32
);
$file->puta(',', $data);
```
***
#### `PutS`
[non-static] Write a buffer to file.

**Parameter**
* `$buffer:any` - The buffer need to write into the file. Required

**Return**

Returns the `FileLoader` instance.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/sample.txt');
$buffer = "This is test string.";
$file->puts($buffer);
```
***
#### `Read`
[non-static] Read the content of file.

**Parameter**
* `$size:number` - The length of read result. Optional

**Return**

Returns the read string or `FALSE` on failure.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->open();
$data = $file->read();
$file->close();
```
***
#### `Scan`
[non-static] Read the line and parse it according to a format.

**Parameter**
* `$format:string` - The format string. Required

**Return**

Returns the output according to specification format.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->open();
$data = $file->scan("%st%dn");
$file->close();
```
***
#### `Seek`
[non-static] Seek to a position of file.

**Parameters**
* `$size:number` - The position want to seek. Required
* `$mode:constant` - The mode of seek. Default value is `SEEK_SET`

**Return**

Returns the `FileLoader` instance if the file hasn't yet opened. Upon seeking successfully returns `0`, otherwise return `-1`.

**The mode of seek**

There are three modes.
* `SEEK_SET` - Set position equal to offset bytes.
* `SEEK_CUR` - Set position to current location plus offset.
* `SEEK_END` - Set position to end-of-file plus offset.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->open();
$file->seek(2);
$file->close();
```
***
#### `Rewind`
[non-static] Rewind the file position to begin of file.

**Parameter**
* Has no parameter.

**Return**

If the file hasn't yet opened, It returns the `FileLoader` instance, Returns `true` on success or `false` on failure.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->open();
$file->seek(5);
$file->rewind();
$file->close();
```
***
#### `Stat`
[non-static] Retrieve the file information.

**Parameter**
* Has no parameter.

**Return**

Returns the `FileLoader` instance if the file hasn't yet opened. Upon success return information array.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->open();
$info = $file->stat();
print_r($info);
$file->close();
```
***
#### `Tell`
[non-static] Retrieve the current position of file.

**Parameter**
* Has no parameter.

**Return**

Returns the current position of the file.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->open();
$file->gets(32);
$position = $file->tell();
$file->close();

echo $position;
```
***
#### `Truncate`
[non-static] Truncate the file.

**Parameter**
* `$length:number` - The length want to truncate. Required

**Return**

Upon success return `true`, otherwise.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./media/sample.txt');
$file->open();
$file->truncate(rand(1, $file->size()));
$file->rewind();
$data = $file->read($file->size());
$file->close();

echo $data;
```
***
#### `Write`
[non-static] Write data buffer to the file.

**Parameter**
* `$buffer:any` - The data buffer want to write. Required

**Return**

Returns the number of length writen data, or `false` on failure.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->write("This is the text sample.");
```
***
#### `Append`
[non-static] Append data buffer to the file.

**Parameter**
* `$buffer:any` - The data buffer want to append. Required

**Return**

Returns the length of writen data, or return `false` on failure.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->append("The log time");
```
***
#### `Touch`
[non-static] Sets access and modification time to the file.

**Parameter**
* Has no parameter.

**Return**

Returns `true` on success, or `false` on failure.

**Example**
```php
use Zuuda\FileLoader;

$file = new FileLoader('./test/sample.txt');
$file->touch();
```