> *Application used to organize drivers and services in an application.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Booting`
[static] Boot the application

**Parameter**
* Has no parameter.

**Return**

Returns the self `Application` instance.

**Example**
```php
use Zuuda\Application as App;

app::booting();
```
***
#### `SetReporting`
[non-static] Setup how to display or report error occurs in runtime.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Application` instance.

**Example**
```php
use Zuuda\Application as App;

app::booting()->setReporting();
```
***
#### `SecureMagicQuotes`
[non-static] Secure the magic quotes in input strings.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Application` instance.

**Example**
```php
use Zuuda\Application as App;

app::booting()->secureMagicQuotes();
```
***
#### `UnregisterGlobals`
[non-static] Clear the global super arrays.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Application` instance.

**Example**
```php
use Zuuda\Application as App;

app::booting()->UnregisterGlobals();
```
***
#### `Start`
[non-static] Start the application.

**Parameter**
* Has no parameter.

**Return**

Returns the self `Application` instance.

**Example**
```php
use Zuuda\Application as App;

app::booting()
  ->setReporting()
  ->secureMagicQuotes()
  ->unregisterGlobals()
  ->start();
```