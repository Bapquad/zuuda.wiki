> *Setup and retrieve user authentication data.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Has`
[static] Checks the authentication data whether had existed.

**Parameter**
* `$data:string` - The name of authentication data. Optional

**Return**

Returns the boolean value, If the data has existed, it returns `true` value.

**Example**
```php
use Zuuda\Auth;

if(auth::has('_id')) 
{
  echo auth::_id(); 
}
```
***
#### `All`
[static] Get all of authentication data.

**Parameter**
* Has no parameter.

**Return**

Returns the authentication data array.

**Example**
```php
use Zuuda\Auth;

$auth = auth::all(); 
print_r($auth);
```
***
#### `GetAll`
[static] Get all of authentication data.

**Parameter**
* Has no parameter.

**Return**

Returns the authentication data array.

**Example**
```php
use Zuuda\Auth;

$auth = auth::getall(); 
print_r($auth);
```
***
#### `Get`
[static] Retrieve the authentication data. If it isn't exists,returns `NULL`. Optional

**Parameter**
* `$name:string` - The name of the authentication data. Optional

**Return**

Returns the authentication data, or return `NULL` it the data hasn't exists.

**Example**
```php
use Zuuda\Auth;

$name = auth::get('name'); 
echo $name;
```
You can retrieve the data with name of the auth data actions like as a method.
```php
use Zuuda\Auth;

$name = auth::name();
echo $name;
```
***
#### `Data`
[static] Retrieve the authentication data.

**Parameter**
* `$name:string` - The name of the authentication data. Optional

**Return**

Returns the authentication data.

**Example**
```php
use Zuuda\Auth;

$name = auth::data('name');
echo $name;
```
***
#### `Role`
[static] Matches the application's authorization data. If the authentication has the role data key with the value isn't match role data key in config of application, it will direct to forbidden status.

**Parameter**
* `$name:string` - The name of the authentication role. Required

**Return**

Returns the `NULL` value.

**Example**
```php
// File: ./config.php

$configs = array(
  ...
  'AUTH' => array(
    'apply_key' => 'right', 
    'login_url' => '/login', 
  ), 
  ...
);
```
***
#### `Apply`
[static] Matches the application's authorization data. If the authentication has the role data key with the value isn't match role data key in config of application, it will direct to forbidden status.

**Note:** This method is alias to [`Auth::Role()`](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BAuth%5D#Role)

**Parameter**
* `$name:string` - The name of the authentication role. Required

**Return**

Returns the `NULL` value.
***
#### `Login`
[static] Redirect to login page.

**Parameter**
* `$str:string` - The login url string. Optional

**Return**

Returns the `NULL` value.

If configs array has login url, it will redirect to this url. And you assign the login url to the parameter, it will direct to the url in parameter.
***
#### `Status`
[static] Checks the status of the authentication.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value, if the authentication is actived, it return `true`, otherwise.

**Example**
```php
use Zuuda\Auth; 

$active = auth::status(); 
var_dump($active); 
```
***
#### `Register`
[static] Register the data to authentication data.

**Parameter**
* `$data:array` - The data array you want to register. Required

**Return**

Returns the authentication data array.

**Example**
```php
use Zuuda\Auth; 

$data = array(
  'name' => 'John Paul', 
  'mail' => 'john@example.com', 
);
auth::register($data); 
echo auth::name();
```
***
#### `Make`
[static] Make the data to authentication data.

**Parameter**
* `$data:array` - The data stored to authentication data. Required

**Return**

Returns the authentication data array.

**Example**
```php
use Zuuda\Auth; 

$data = array(
  'name' => 'John Paul', 
  'mail' => 'john@example.com', 
); 
auth::make($data); 
echo auth::name(); 
```
***
#### `Destroy`
[static] Delete the authentication data.

**Parameter**
* Has no parameter.

**Return**

Returns the `true` value.

**Example**
```php
use Zuuda\Auth; 

auth::destroy();
```
***
#### `Update`
[static] Update the authentication data.

**Parameter**
* `$data:string` - The new authentication data array. Required

**Return**

Returns the authentication data array.

**Example**
```php
use Zuuda\Auth;

$data = array(
  'name' => 'John Paul', 
  'mail' => 'paul@example'
);
auth::update($data);
```
***
#### `Instance`
[static] Retrieve the singleton of the auth class.

**Parameter**
* Has no parameter.

**Return**

Returns the `Auth` singleton instance.

**Example**
```php
use Zuuda\Auth;

var_dump(auth::instance());
```