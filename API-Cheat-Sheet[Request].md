> *Handle the request data.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[non-static] Retrieve the `Request` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the `Request` instance.

**Example**
```php
use Zuuda\Request;

$req = request::instance();
```
***
#### `All`
[static] Retrieves all data in request.

**Parameter**
* Has no parameter.

**Return**

Returns the data array.

**Example**
```php
use Zuuda\Request;
$data = request::all();
```
***
#### `Has`
[static] Check the data whether it has existed or not.

**Parameter**
* `$name:string` - The data name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Request;

if(request::has('mail')) 
{
  echo "Email: " . request::mail();
}
```
***
#### `HasNot`
[static] Check the data whether it hasn't exists, otherwise.

**Parameter**
* `$name:string` - The data name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Request;

if(request::hasnot('name'))
{
  echo "Request is miss the name";
}
```
***
#### `Not`
[static] Check the data whether it hasn't exists, otherwise.

**Parameter**
* `$name:string` - The data name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Request;
if(request::not('name'))
{
  echo "The request is miss the name";
}
```
***
#### `Params`
[static] Retrieves all data in request.

**Parameter**
* Has no parameter.

**Return**

Returns data array.

**Example**
```php
use Zuuda\Request;
$data = request::params();
```
***
#### `Body`
[static] Retrieve the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the request data.

**Example**
```php
use Zuuda\Request;
$data = request::body();
$name = request::body('name');
```
***
#### `Data`
[static] Retrieve the data.

**Parameter**
* `$data:string` - The data name. Optional

**Return**

Returns the data or request.

**Example**
```php
use Zuuda\Request;
$data = request::data();
echo request::data('name');
```
***
#### `Get`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data item name. Optional

**Return**

Returns the data of request.

**Example**
```php
use Zuuda\Request;

// Get all data.
$data = request::get();

// Get the data item
$name = request::get('name');
```
***
#### `Param`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the data of request.

**Example**
```php
use Zuuda\Request;

// Get all data.
$data = request::param();

// Get data item.
$name = request::param('name')
```
***
#### `Input`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the data of request.

**Example**
```php
use Zuuda\Request;

// Get all data.
$data = request::input();

// Get data item.
$name = request::input('name');
```
***
#### `Except`
[static] Retrieves the data except the given param.

**Parameter**
* `...:list` - The list of excepting. Required

**Return**

Returns the data array.

**Example**
```php
use Zuuda\Request;

$data = request::except('uuid');
```
***
#### `Length`
[static] Retrieves the number of inputs in request.

**Parameter**
* Has no parameter.

**Return**

Returns the length of request.

**Example**
```php
use Zuuda\Request;

echo request::length();
```
***
#### `Empty`
[static] Check the request whether it is empty or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Request;

if(request::empty()) 
{
  echo "The request has empty."
}
```
***
#### `Merge`
[static] Merge the data.

**Parameter**
* `$data:array` - The data array. Required

**Return**

Returns merged data array.

**Example**
```php
use Zuuda\Request;

request::merge(array(
  'name' => "John Paul", 
  'age' => 32
));
```
***
#### `File`
[static] Retrieves the file item.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the file data item.

**Example**
```php
use ZuudaRequest;

$upload = request::file('upload');

// Get all file
$files = request::file();
```
***
#### `Files`
[static] Retrieves all the file.

**Parameter**
* `$name:string` - The input file name. Optional

**Return**

Returns the uploaded file data array.

**Example**
```php
use Zuuda\Request;

$files = request::files(); 

// Get the file item.
$upload = request::files('upload');
```
***
#### `Encrypt`
[static] Encrypt the request data.

**Parameter**
* `$name:string` - The data item name. Required

**Return**

Returns the `Request` instance.

**Example**
```php
use Zuuda\Request;

$pwd = request::encrypt('password');
```
***
#### `Hash`
[static] Encrypt request data.

**Parameter**
* `$name:string` - The data name. Required

**Return**

Returns the `Request` instance.

**Example**
```php
use Zuuda\Request;

$pwd = request::hash('password');
```