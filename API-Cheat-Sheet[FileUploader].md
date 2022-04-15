> *Handle the upload files.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieve the singleton instance of `FileUploader` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `FileUploader` class.

**Example**
```php
use Zuuda\FileUploader as Uploader;

$upload = uploader::instance();
```
***
#### `Config`
[non-static] Config the file uploader.

**Parameter**
* `$options:array` - The options of the upload config. Required

**Return**

Returns the singleton `FileUploader` instance.

**The config options**
* `store_dir` - Upload directory.
* `allow_max_upload_length` - Max number of files.
* `allow_max_upload_size` - Max size of upload.
* `allow_max_input_length` - Max number of files on each input.
* `allow_max_input_size` - Max size of the file.
* `allow_type` - List of types allowed for uploading.

**Example**
```php
use Zuuda\FileUploader as Uploader;

$upload = uploader::instance();
$upload->config(array(
  'store_dir' => "upload/", 
  'allow_type' => ['application/x-zip-compressed'], 
  'allow_max_upload_length' => 10, 
  'allow_max_upload_size' => 0.1, // MB
  'allow_max_input_length' => 3, 
  'allow_max_input_size' => 1, // MB
));
```
***
#### `NotEmpty`
[non-static] Check the uploader whether has a uploaded file.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    $upload = uploader::instance();
    if($upload->notEmpty()) 
    {
      echo "Has file";
    }
  }
}
```
***
#### `IsEmpty`
[non-static] Check the uploader whether is empty or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    if(uploader::instance()->isEmpty()) 
    {
      echo "The uploader is empty";
    }
  }
}
```
***
#### `Data`
[non-static] Retrieve the data of uploader information.

**Parameter**
* `$item:string` - The string is present the information item. Optional

**Return**

Returns uploader information.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  { 
    $upload = uploader::instance()->data();
    $upload_icon = uploader::instance()->data('icon');
  }
}
```
***
#### `Has`
[non-static] Check the upload information whether has exist or not.

**Parameter**
* `$item:string` - The string is present the upload info want to check. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    if(uploader::instance()->has('icon')) 
    {
      echo "The icon uploaded".
    }
  }
}
```
***
#### `IsAll`
[non-static] Check the uploader selected all.

**Parameter**

* Has no parameter.

**Return**

Returns `true` if uploader selected all.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    if(uploader::instance()->isAll()) 
    {
      echo "Selected all!";
    }
  }
}
```
***
#### `IsFile`
[non-static] Check selected input whether is a single file input.

**Parameter**
* Has no parameter.

**Return**

Returns `true` on selected input isn't multiple input.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    if(uploader::instance()->isFile()) 
    {
      echo "Uploader selected single file input".
    }
  }
}
```
***
#### `IsFileList`
[non-static] Check the selected input whether it is file list or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    if(uploader::instance()->isFileList()) 
    {
      echo "File input is multiple input";
    }
  }
}
```
***
#### `IsCustom`
[non-static] Check the selected input whether it has many accessor.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**

We have input with many accessor, Ex: input `icon[A][B][C]]﻿`
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    if(uploader::instance()->isCustom()) 
    {
      echo "The file uploader is custom type.";
    }
  }
}
```
***
#### `SelectAll`
[non-static] Select all input in the uploader.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    uploader::instance()->selectAll();
    if(uploader::instance()->isAll())
    {
      echo "Selected all.";
    }
  }
}
```
***
#### `Select`
[non-static] Select the file input in uploader.

**Parameter**
* `$input:string` - The name of input need to select, for select all use (`*`). Required

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    uploader::instance()->select("*");
    if(uploader::instance()->isAll())
    {
      echo "Select all.";
    }
  }
}
```
***
#### `Name`
[non-static] Setup or retrieve the name of selected input.

**Parameter**
* `$name:string` - The name want to change for selected input. Optional

**Return**

Returns the name field of the selected input.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    uploader::instance()->select('icon');
    $name = uploader::instance()->name();
    echo $name;
  }
}
```
***
#### `ChangeName`
[non-static] Change the name of the selected input.

**Parameter**
* `$name:string` - The name want to change. Required

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    uploader::instance()->select('icon')->changeName('newname');
  }
}
```
***
#### `Type`
[non-static] Retrieve the type of the selected input.

**Parameter**
* Has no parameter.

**Return**

Returns the type of the selected input.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    $type = uploader::instance()->select('icon')->type();
    print_r($type);
  }
}
```
***
#### `Size`
[non-static] Retrieve the size of selected input.

**Parameter**
* `$unit:string` - The unit of size such as `MB`, `KB`. Default value is `Byte`

**Return**

Returns the size of the selected input.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    $size = uploader::instance()->select('icon')->size();
    echo $size;
  }
}
```
***
#### `Length`
[non-static] Retrieve the length of files on selected input.

**Parameter**
* Has no parameter.

**Return**

Returns the number of length of files on selected input.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    $length = uploader::instance()->select('icon')->length();
    echo $length;
  }
}
```
***
#### `Status`
[non-static] Retrieve the status of selected input.

**Parameter**
* Has no parameter.

**Return**

Returns the status of selected input.
* `0` - The upload is OK.
* `1` - The upload type not in allowed type.
* `2` - The upload length over allowed length.
* `3` - The upload size over allowed size.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    if(uploader::instance()->select('icon')->status())
    {
      echo "The upload is not ok.";
    }
  }
}
```
***
#### `Problem`
[non-static] Retrieve the status of selected input.

**Parameter**
* Has no parameter.

**Return**

Returns the status of selected input.
* `0` - The upload is OK.
* `1` - The upload type not in allowed type.
* `2` - The upload length over allowed length.
* `3` - The upload size over allowed size.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    if(uploader::instance()->select('icon')->problem())
    {
      echo "The upload is not ok.";
    }
  }
}
```
***
#### `StoreTo`
[non-static] Store the file in selected inputs.

**Parameter**
* `$store_dir:string` - The directory for store. Required

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    uploader::instance()
      ->select("*")
      ->storeTo('./media/photos/');
  }
}
```
***
#### `CopyTo`
[non-static] Store the files in selected input.

**Parameter**
* `$store_dir:string` - The directory for store. Required

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    uploader::instance()
      ->select("*")
      ->copyTo("./media/photo/");
  }
}
```
***
#### `MoveTo`
[non-static] Store the files in selected input.

**Parameter**
* `$store_dir:string` - The directory for store. Required

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction()
  {
    uploader::instance()
      ->select("*")
      ->moveTo('./media/photo/');
  }
}
```
***
#### `Store`
[non-static] Store the files in selected input.

**Parameter**
* `$store_dir:string` - The directory want to store files. Optional

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    uploader::instance()->select('icon')->store();
  }
}
```
***
#### `Upload`
[non-static] Upload the files in selected input.

**Parameter**
* `$store_dir:string` - The directory want to upload files. Required

**Return**

Returns the singleton instance of `FileUploader`.

**Example**
```php
use Zuuda\FileUploader as Uploader;

class ExampleController extends Controller
{
  function UploadAction() 
  {
    uploader::instance()->select("*")->upload();
  }
}
```