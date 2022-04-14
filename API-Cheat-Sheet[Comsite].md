> *Handle the boardcast of the application.*

**Parameter**
* Has no parameter.
***
### Introduction
`Comsite` provide you way to boardcast your website. For instance, a boardcast you must be have following config.

```php
$configs = array(
  ...
/**
 * Config the boardcast, it offer use Redis driver.
 */
  'BOARDCAST' => array(
    'server' => array(
      'default' => 'redis', 
      'channel_name' => 'Your site channel', 
      'active' => true, 
    ), 
    'redis' => array(
      'host_addr' => '127.0.0.1', 
      'host_port' => '6379'
    ), 
    'pusher' => array(), 
    '...' => array(), 
  ), 
  ...
);
```
Currently, Your system use *Redis* for boardcast main driver. Let's install a *Redis* server.
***
### Methods
#### `Instance`
[static] Get singleton of `Comsite` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Comsite` class.

**Example**
```php
use Zuuda\Comsite;

$boardcast = comsite::instance();
```
***
#### `GetInstance`
[static] Get singleton instance of `Comsite` class.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton of the `Comsite` instance.

**Example**
```php
use Zuuda\Comsite;

$comsite = comsite::getInstance();
```
***
#### `Connect`
[static] Connect the boardcast to data driver.

**Parameter**
* `$args:any` - The application instance or data driver connection information array.

**Return**

Returns the `Comsite` instance.

**Example**
```php
use Zuuda\Comsite;

// Connect to data driver
comsite::instance()->connect('localhost', '6789');
```
***
#### `IsConnected`
[static] Check the connect whether it is connected or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\Comsite;

$connected = comsite::instance()->isConnected();
if($connected) 
{
  echo "Boardcast is ready!";
}
```
***
#### `Redis`
[static] Retrieves the *Redis* server.

**Parameter**
* Has no parameter.

**Return**

Returns the `Redis` instance.

**Example**
```php
use Zuuda\Comsite;

$redis = comsite::instance()->connect('localhost', '6789')->redis();
var_dump($redis);
```
***
#### `Set`
[static] Set a data key-value pair into boardcast.

**Parameters**
* `$name:string` - The key name of stored data. Required
* `$value:string` - The value of stored data. Required

**Return**

Returns the `Comsite` instance.

**Example**
```php
use Zuuda\Comsite;

// Connect to server
$boardcast = comsite::instance()->connect('localhost', '6789');

if($boardcast->isConnected()) 
{
  $boardcast->set('greet', "Welcome to BDL");
}
```
***
#### `Get`
[static] Get the stored data.

**Parameter**
* `$name:string` - The name of stored data. Required

**Return**

Returns the stored value.

**Example**
```php
use Zuuda\Comsite;

// Connect to server
$boardcast = comsite::instance()->connect('localhost', '6789');
if($boardcast->isConnected()) 
{
  $boardcast->set('greet', "Welcome to BDL"); 

  // Retrieve the data
  $greet = $boardcast->get('greet');

  echo $greet;
}
```
***
#### `Unlink`
[static] Delete the stored data.

**Parameter**
* `$name:string` - The name of stored data want to delete. Required

**Return**

Returns the `Comsite` instance.

**Example**
```php
use Zuuda\Comsite;

// Connect to server
$boardcast = comsite::instance()->connect('localhost', '6789'); 

if($boardcast->isConnected()) 
{
  $boardcast->set('greet', 'Welcome to BDL'); 
  $greet = $boardcast->get('greet');
  echo "Get: ".$greet;
  $boardcast->unlink('greet');
  $greet = $boardcast->get('greet');
  echo "Get: ".$greet;
}
```
***
#### `Server`
[static] Create boardcast server instance.

**Parameter**
* Has no parameter.

**Return**

Returns boardcast server instance.

**Example**
```php
use Zuuda\Comsite;

// Make a server instance.
$boardcast = comsite::instance()->connect('localhost', '6789'); 
if($boardcast->isConnected()) 
{
  $boardcast->server()->connect('localhost', '3000');
}
```
***
#### `Client`
[static] Create a client boardcast instance.

**Parameter**
* Has no parameter.

**Return**

Returns the client boardcast instance.

**Example**
```php
use Zuuda\Comsite;

// Make a client instance.
$boardcast = comsite::instance()->connect('localhost', '6789');
if($boardcast->isConnected()) 
{
  $boardcast->client()->connect('localhost', '3000');
}
```
***
#### `ServiceHost`
[static] Retrieve the host of boardcast.

**Parameter**
* Has no parameter.

**Return**

Returns the host of server.

**Example**
```php
use Zuuda\Comsite;

$boardcast = comsite::instance()->connect('localhost', '6789');

if($boardcast->isConnected())
{
  $boardcast->client()->connect('localhost', 3000);
  echo $boardcast->serviceHost();   // output: localhost
}
```
***
#### `ServicePort`
[static] Retrieve the service port.

**Parameter**
* Has no parameter.

**Return**

Returns the port of server.

**Example**
```php
use Zuuda\Comsite;

$boardcast = comsite::instance()->connect('localhost', 6789); 

if($boardcast->isConnected()) 
{
  $boardcast->client()->connect('localhost', 3000); 
  echo $boardcast->servicePort();    // output: 3000
}
```
***
#### `ServiceRole`
[static] Retrieve the role of server instance.

**Parameter**
* Has no parameter.

**Return**

Returns the role of the server instance.

**Example**
```php
use Zuuda\Comsite;

$boardcast = comsite::instance()->connect('localhost', 6789);
if($boardcast->isConnected()) 
{
  $boardcast->server()->connect('localhost', 3000); 
  echo $boardcast->serviceRole();  // output: server
}
```