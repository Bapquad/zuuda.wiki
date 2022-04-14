> *Handle the cache of the application.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Get`
[non-static] Retrieve the data array from cache file.

**Parameter**
* `$file_path:string` - The file path string. Required

**Return**

Returns the data array.

**Example**
```php
use Zuuda\Cache;

$cache = new Cache;
$cached_data = $cache->get('path/to/cache_file');
```
***
#### `Set`
[non-static] Store the data to cache file.

**Parameter**
* `$file_path:string` - The cached file path string. Required
* `$data:array` - The stored data want to cache. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Cache;

$cache = new Cache;
$data = array(
  'name' => 'John Paul', 
  'mail' => 'john@example.com',
);
$cache->set('path/to/cache_file', $data);
```
***
#### `Clear`
[static] Clear the cache.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Cache;

// Clear the cached data.
cache::clear();
```