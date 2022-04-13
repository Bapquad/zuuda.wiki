> *Contains general functions of Zuuda PHP Framework.*
### Functions
#### `base`
Used to return the base url of the path.

**Parameter**
* `$path:string` - The path to an URL. This param accept `NULL` value. Required

**Return**

Returns the string is present a base URL of the `$path`.

**Example**
```php
<?php echo base("/login") ?>
```
***
#### `asset`
Retrieves the absolute path of the relative asset path.

**Parameters**
* `$file_path:string` - The string of file path. Required
* `$file_flag:boolean` - Parse the path in file system or web path. Default value is false

**Return**

Returns the string is present the absolute path from the asset's relative path.

**Example**
```php
$css = asset('skin/css/style.css');
$logo = asset('skin/img/logo.png');
```
***
#### `back`
Back to the previous step of history.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
route::post('/login', function($req, $res) 
{
  if(false) 
  {
    back();
  }
});
```
***
#### `abort`
Abort a page process and display error page.

**Parameters**
* `$code:number` - The error code, Default value is `404`
* `$message:string` - The message string. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
abort(404, "Ops! This page hasn't found.");
```
***
#### `direct`
Direct to the specify page.

**Parameter**
* `$path:string` - The path you want to go. Required

**Return**

Returns the `NULL` value.

**Example**
```php
route::post('/login', function($req, $res) 
{
  if(true) 
  {
    direct('/success');
  } 
});
```
***
#### `move`
Move the file from old path to new path.

**Parameter**
* `$old_path:string` - The old path of the file. Required
* `$new_path:string` - The new path of the file. Required

**Return**

Returns boolean value, if success, it returns the `true` value, and otherwise.

**Example**
```php
route::get('/upload', function($req, $res) 
{
  move('/tmp/media/tempIMG.jpg', '/media/photo01.jpg');
});
```
***
#### `report`
Write or append the report content.

**Parameter**
* `$content:string` - The content of report you want to log. Required

**Return**

Returns the `NULL` value.

**Example**
```php
if(false) 
{
  report("Your system has some problems. Your file hadn't uploaded.");
}
```
The report content will writen or append into *./tmp/logs/report.log* file.
***
#### `padnum`
Padding the zero character before the number.

**Parameters**
* `$input:number` - The input number. Required
* `$length:number` - The length of padding. Default value is `5`

**Return**

Returns the string is number padded by zero characters.

**Example**
```php
$id = 10;
$item_id = padnum($id, 5);
echo $item_id;
```
The retrieved output is
```
00010
```
***
#### `encrypt`
Encrypting the string to encrypted string.

**Parameter**
* `$str:string` - The string you want to encrypt. Required

**Return**

Returns the encrypted string.

**Example**
```php
$name = "John Paul";
$encrypt_name = encrypt($name);
```
***
#### `decrypt`
Decrypting the encrypted string to normal string.

**Parameter**
* `$encrypted_str:string` - The encrypted string. Required

**Return**

Returns the string from encrypted string.

**Example**
```php
$decrypt = decrypt(encrypt("Hi! Paul"));
```
***
#### `ndefine`
Define a constant. If the constant had existed, it is abort.

**Parameter**
* `$const_name:string` - The name of the constant. Required
* `$const_value:any` - The value of the constant. Required

**Return**

Returns the `NULL` value.

**Example**
```php
ndefine('question', "?");
```