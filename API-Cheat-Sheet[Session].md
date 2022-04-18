> *Handle the application's session.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieves the singleton `Session` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

$session = session::instance();
```
***
#### `GetInstance`
[static] Retrieves the singleton `Session` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

$session = session::getInstance();
```
***
#### `Register`
[static] Register the session data.

**Parameters**
* `$name:string` - The variable name. Required
* `$value:any` - The session data would be stored. Required

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello World!");
```
***
#### `Modify`
[static] Modify the session data.

**Parameters**
* `$name:string` - The variable name. Required
* `$data:any` - The data of session variable. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
session::modify('greet', "Welcome to page");
```
***
#### `Unregister`
[static] Delete the session data.

**Parameter**
* `$name:string` - The variable name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
session::unregister('greet');
```
***
#### `Remove`
[static] Delete the session data.

**Parameter**
* `$name:string` - The variable name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
session::remove('greet');
```
***
#### `GetData`
[static] Retrieve all of session data.

**Parameter**
* Has no parameter.

**Return**

Returns the result data array.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
$data = session::getData();
```
***
#### `GetAll`
[static] Retrieves all of session data.

**Parameter**
* Has no parameter.

**Return**

Returns the result data array.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
$data = session::getAll();
```
***
#### `All`
[static] Retrieves all of session data.

**Parameter**
* Has no parameter.

**Return**

Returns the result data array.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
$data = session::all();
```
***
#### `Set`
[static] Modify the session data.

**Parameter**
* `$name:string` - The variable name. Required
* `$data:any` - The modified data. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
session::set('greet', "Welcome to page");
```
***
#### `Get`
[static] Retrieves the session data.

**Parameter**
* `$name:string` - The variable name. Required

**Return**

Returns the result data of given variable.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
$greet = session::get('greet');
```
***
#### `Has`
[static] Check the session variable whether it is existed or not.

**Parameter**
* `$name:string` - The variable name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Session;

session::register('greet', "Hello world!");
if( session::has('greet') ) 
{
  $greet = session::get('greet');
  echo $greet;
}
```
***
#### `Init`
[static] Initializes the data session.

**Parameter**
* `$name:string` - The session variable name. Required
* `$data:array` - The data array. Optional

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::init('cart');
```
***
#### `Pull`
[static] Pull the data to current repository.

**Parameter**
* `$name:string` - The variable name. Required

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')->commit();
```
***
#### `Push`
[static] Push the item data to session array variable.

**Parameter**
* `$data:any` - The stored data. Required

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')->push(
  array('name' => "coconut"), 
  array('price' => 2.00), 
  array('quantity' => 2)
);
```
***
#### `Find`
[static] Find the data item.

**Parameter**
* `$key:string` - The key name of data in repository. Required

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')
  ->find('conta')
  ->edit(
    array('name'=>"Coconut"), 
    array('price'=>2.00), 
    array('quantity'=>2)
  )->commit();
```
In above example, if the find functon couldn't found the item, it will be automatically generated a key with en empty data array.
***
#### `Edit`
[static] Edit the stored data in repository.

**Parameter**
* `...:list` - The list of data want to modify. Required

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')
  ->find('conta')
  ->edit(
    array('name' => "Coconut"), 
    array('price' => 2.00), 
    array('quantity' => 1)
  )->commit();
```
***
#### `Commit`
[static] Commit the data to repository.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Session;

session::pull('cart')->find('conta')
  ->edit(
    array('name'=>"Coconut"), 
    array('price'=>2.00), 
    array('quantity'=>2)
  )->commit();
```
***
#### `Status`
[static] Retrieve the data of session.

**Parameter**
* Has no parameter.

**Return**

Returns the result data array.

**Example**
```php
use Zuuda\Session;

$session_data = session::status();
```
***
#### `Merge`
[static] Modify the data of session repository.

**Parameter**
* `...:list` - The list of data want to modify. Required

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')->find('conta')
  ->merge(
    array('name'=>"Coconut"), 
    array('price'=>2.00), 
    array('quantity'=>2)
  )->commit();
```
***
#### `Erase`
[static] Erase the current data.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')->find(1)->erase()->commit();
```
***
#### `Empty`
[static] Empty the data repository.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton `Session` instance.

**Example**
```php
use Zuuda\Session;

session::pull('cart')->find(1)->empty()->commit();
```