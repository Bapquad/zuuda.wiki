> *An utility allows make the flash message.*

**Parameter**
* Has no parameter.

The `Flash` support the call static for create the data.

**Example**
```php
use Zuuda\Flash;

flash::success("You created item successfully");

if(flash::has('success')) 
{
  echo flash::success();
}
```
***
### Methods
#### `Instance`
[static] Retrieve the singleton instance of `Flash`.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Flash`.

**Example**
```php
use Zuuda\Flash;

$flash = flash::instance();
```
***
#### `GetInstance`
[static] Retrieve the singleton instance of `Flash`.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Flash`.

**Example**
```php
use Zuuda\Flash;

$flash = flash::getInstance();
```
***
#### `Clear`
[static] Clear the flash data.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Flash;

flash::clear();
```
***
#### `Has`
[static] Check the flash whether has data or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Flash;

flash::error('The error msg');
if(flash::has('error')) 
{
  echo "Declared flash for error.";
}
```