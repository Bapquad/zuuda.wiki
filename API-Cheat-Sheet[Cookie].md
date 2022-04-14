> *Handle the application's cookie.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieve the singleton instance of `Cookie` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Cookie`.

**Example**
```php
use Zuuda\Cookie;

$cookie = cookie::instance(); 
var_dump($cookie);
```
***
#### `GetInstance`
[statis] Retrieve the singleton instance of `Cookie` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance `Cookie` class.

**Example**
```php
use Zuuda\Cookie;

$cookie = cookie::getInstance();
var_dump($cookie);
```
***
#### `Start`
[static] Start the cookie service.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Cookie;

$cookie = cookie::instance();
$cookie->start();
```
***
#### `Register`
[static] Register data into the cookie.

**Parameters**
* `$name:string` - The string is present the name of store data. Required
* `$data:any` - The stored data. Required

**Return**

Returns the boolean value. If stored successfully, it return `true`, ortherwise.

**Example**
```php
use Zuuda\Cookie;

cookie::register('greet', "Hello world");
```
***
#### `Modify`
[static] Modify the cookie data.

**Parameters**
* `$name:string` - The string is present the name of data. Required
* `$data:any` - The data want to store into cookie.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Cookie;

cookie::register('greet', "Hello world");
cookie::modify('greet', "Welcome");
$greet = cookie::get('greet');
echo $greet;
```
***
#### `Unregister`
[static] Remove the data from cookie.

**Parameter**
* `$name:string` - The string is present the name of stored data. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Cookie;

cookie::register('greet', "Hello world");
cookie::unregister('greet');
```
***
#### `GetData`
[static] Retrieve all data in the cookie store.

**Parameter**
* Has no parameter.

**Return**

Returns the result all of data in cookie.

**Example**
```php
use Zuuda\Cookie;

cookie::register('greet', "Hello world");
$data = cookie::getData();
print_r($data);
```
***
#### `GetAll`
[static] Retrieve all of data stored in the cookie.

**Parameter**
* Has no parameter.

**Return**

Returns the result data stored in the cookie.

**Example**
```php
use Zuuda\Cookie;

cookie::register('greet', "Hello world");
$data = cookie::getAll();
print_r($data);
```
***
#### `All`
[static] Retrieve all of data stored in the cookie.

**Parameter**
* Has no parameter.

**Return**

Returns the result all of data stored in the cookie.

**Example**
```php
use Zuuda\Cookie;

cookie::register('greet', "Hello world");
$data = cookie::all();
print_r($data);
```
***
#### `Set`
[static] Save the data to the cookie.

**Parameters**
* `$name:string` - The name of data want to modify. Required
* `$data:string` - The data string want to store into cookie. Required

**Return**

Returns the boolean value. If setup data successfully, it return the `true` value, otherwise.

**Example**
```php
use Zuuda\Cookie;

cookie::register('name', "John Paul");
cookie::set('name', "Alexander");
$name = cookie::get('name'); 
echo $name;
```
***
#### `Has`
[static] Check the data whether it is stored in the cookie or not.

**Parameter**
* `$name:string` - The name of data want to check. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Cookie;

cookie::register('name', "John Paul");
if(cookie::has('name')) 
{
  echo "Saved";
}
```
***
#### `Get`
[static] Retrieve the data specified in given name.

**Parameter**
* `$name:string` - The string is present the name of data want to retrieve. Required

**Return**

Returns the data of given name.

**Example**
```php
use Zuuda\Cookie;

cookie::register('name', "John Paul");
$name = cookie::get('name');
echo $name;
```