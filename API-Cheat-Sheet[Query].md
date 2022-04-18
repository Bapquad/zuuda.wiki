> *Handle the query data.*

**Parameter**
* Has no parameter.

***
### Methods
#### `All`
[static] Retrieves all data in query.

**Parameter**
* Has no parameter.

**Return**

Returns the data array.

**Example**
```php
use Zuuda\Query;

$data = query::all();
```
***
#### `Has`
[static] Check the data whether is exist or not.

**Parameter**
* `$name:string` - The string of name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Query;

if(query::has('name')) 
{
  echo query::name();
}
```
***
#### `HasNot`
[static] Check the data whether hasn't exist, otherwise.

**Parameter**
* `$name:string` - The data name. Required

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Query;

if(query::hasnot('name')) 
{
  echo "Has not data";
}
```
***
#### `Not`
[static] Check the data whether it hadn't exist, otherwise.

**Parameter**
* `$name:string` - The data name. Required

**Return**

Returns the boolean data.

**Example**
```php
use Zuuda\Query; 

if(query::not('name'))
{
  echo "Has not data";
}
```
***
#### `Inputs`
[static] Retrieves all the data in query.

**Parameter**
* Has no parameter.

**Return**

Returns the data array.

**Example**
```php
use Zuuda\Query;

$data = query::inputs();
```
***
#### `Params`
[static] Retrieves the all of data.

**Parameter**
* Has no parameter.

**Return**

Returns the data array.

**Example**
```php
use Zuuda\Query; 

$data = query::params();
```
***
#### `Body`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the data or data array.

**Example**
```php
use Zuuda\Query;
$data = query::body();
$name = query::body('name');
```
***
#### `Data`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the data.

**Example**
```php
use Zuuda\Query;
$data = query::data(); 
$name = query::data('name');
```
***
#### `Get`
[static] Retrieves the data.

**Parameter**
* `$data:string` - The data name. Optional

**Return**

Returns the data.

**Example**
```php
use Zuuda\Query;
$data = query::get();
$name = query::get('name');
```
***
#### `Param`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the data.

**Example**
```php
use Zuuda\Query;
$data = query::param();
$name = query::param('name');
```
***
#### `Input`
[static] Retrieves the data.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the data in query.

**Example**
```php
use Zuuda\Query;
$data = query::input();
$name = query::input('name');
```
***
#### `Instance`
[static] Retrieves the instance.

**Parameter**
* Has no parameter.

**Return**

Returns the `Query` instance.

**Example**
```php
use Zuuda\Query;

$query = query::instance();
```
***
#### `Except`
[static] Retrieves the data except the given data.

**Parameter**
* `...:list` - The list of except data. Required

**Return**

Returns the data of data array.

**Example**
```php
use Zuuda\Query;
$data = query::except('password', 'uuid');
```
***
#### `Length`
[static] Retrieves the number of datas, or number of characters.

**Parameter**
* `$name:string` - The data name. Optional

**Return**

Returns the number of data.

**Example**
```php
use Zuuda\Query;
echo query::count('name');
```
***
#### `Merge`
[static] Merge the data.

**Parameter**
* `$data:array` - The data array. Required

**Return**

Returns the data after merging.

**Example**
```php
use Zuuda\Query;

$data = query::merge(array(
  'name' => "John Paul", 
  'age' => 32
));
```
***
#### `Empty`
[static] Check the query whether it has empty or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Query;
if(query::empty()) 
{
  echo "Query data is empty";
}
```
***
#### `Encrypt`
[static] Encrypt the data.

**Parameter**
* `$name:string` - The string data. Optional

**Return**

Returns the encrypted data.

**Example**
```php
use Zuuda\Query;
$pwd = query::encrypt('password');
```
***
#### `Hash`
[static] Encrypt the data.

**Parameter**
* `$data:string` - The string data. Required

**Return**

Returns the encrypted data.

**Example**
```php
use Zuuda\Query;
$pwd = query::hash('password');
```