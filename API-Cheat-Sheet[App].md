> *Used to run an appware developed by third party.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Use`
[static] Store the app class information.

**Parameters**
* `$class_name:string` - The name of the class. Required
* `$code_of:string` - The scope place app class stored. Optional

**Return**

Returns the app instance hold app class.

**Example**
```php
use Zuuda\App;

$app = app::use('Http\Utility');
```
***
#### `Instance`
[non-static] Used to instance the app class.

**Parameter**
* Has no parameter.

**Return**

The instance of the app class.

**Example**
```php
use Zuuda\App;

$app = app::use('Http\Utility'); 

$utility = $app->instance();
```