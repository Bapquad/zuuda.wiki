> *Handle the application's errors.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieve the singleton instance of `Error` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Error` class.

**Example**
```php
use Zuuda\Error;

$error = error::instance();
```
***
#### `Handle`
[static] Handle the error when occurs in the runtime.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.
***
#### `Trigger`
[static] Trigger an error handle.

**Parameter**
* `$error_msg:string` - The error message would be notified. Required
* `$err_code:number` - The error code. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Error;

error::trigger("The error message would be sent.", 1);
```