> *An utility make output with the script.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Include`
[non-static] Include the script file.

**Parameter**
* `$path:string` - The path string of file script. Required

**Return**

Returns the `Job` instance.

**Example**
```php
use Zuuda\Pob;

$buff = pob::include('./test/buff.php'); 
```
***
#### `Assign`
[non-static] Assign the data.

**Parameter**
* `$name:string` - The name of data. Required
* `$data:any` - The assigned data. Required

**Return**

Returns the `Pob` instance.

**Example 01**
```php
use Zuuda\Pob;

$buff = pob::include('./test/script.php');
$buff->assign('title', "This is a test title");
```
**Example 02**
```php
use Zuuda\Pob;

$buff = pob::include('./test/script.php');
$greet = "Hello world!";
$buff->assign(compact('greet'));
```
***
#### `Build`
[non-static] Build the output.

**Parameter**
* Has no parameter.

**Return**

Returns the built output.

**Example**
```php
use Zuuda\Pob;

$db = pob::include('./test/script.php');
$out = $db->build();
```
***
#### `Store`
[non-static] Store the output to the file.

**Parameter**
* `$path:string` - The file path. Required

**Return**

Returns the result of saving into file.

**Example**
```php
use Zuuda\Pob;

$script = pob::include('./test/script.php'); 
$script->store('./test/file.txt');
```
***
#### `Touch`
[non-static] Touch the file.

**Parameter**
* `$path:string` - The path string of the file. Required

**Return**

Returns the result of storing the file.

**Example**
```php
use Zuuda\Pob;

$script = pob::include('./test/script.php');
$script->touch('./test/file.txt');
```