> *Handle the application's configurations.*

**Parameter**
* Has no parameter.
***
### Methods
#### `Instance`
[static] Retrieve the singleton of the `Config` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton of the `Config` class.

**Example**
```php
use Zuuda\Config;

$config = config::instance();
```
***
#### `GetInstance`
[static] Get singleton instance of `Config` class.

**Parameter**
* Has no parameter.

**Return**

Returns the `Config` singleton instance.

**Example**
```php
use Zuuda\Config;

$config = config::getInstance();
```
***
#### `Get`
[static] Retrieve the value of config.

**Parameter**
* `$name:string` - The name of the config. Required

**Return**

Returns the stored data from application's config.

**Example**
```php
use Zuuda\Config;

$config = config::instance();
$datasource = $config::get('DATASOURCE');
```
***
#### `Set`
[static] Setup the data into the application's config.

**Parameters**
* `$name:string` - The name of the config. Required
* `$value:any` - The value of the config. Required

**Return**

Returns the `Config` instance.

**Example**
```php
use Zuuda\Config;

$config = config::instance();
$config->set('greet', 'Hello world!');
```
***
#### `Die`
[static] Delete the value from the config.

**Parameter**
* `$name:string` - The name of the config want to delete. Required

**Return**

Returns the `Config` instance.

**Example**
```php
use Zuuda\Config;

$config = config::instance(); 
$config->set('greet', 'Hello world!');
$config->die('greet');
```
***
#### `Has`
[static] Check the config whether it had existed or not.

**Parameter**
* `$name:string` - The name of config want to check. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Config;

$config = config::instance();
$config->set('greet', 'Hello world!');
if($config->has('greet')) 
{
  echo 'The greet config is existed';
}
```
***
#### `Trans`
[static] Setup the translated data.

**Parameter**
* `$data:array` - The translated data want to setup. Required

**Return**

Returns the `Config` instance.

**Example**
```php
use Zuuda\Config;

$config = config::instance();
$config->trans(array(
  'greet' => 'Hello world'
));
```