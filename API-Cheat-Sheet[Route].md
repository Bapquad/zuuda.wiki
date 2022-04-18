> *Handle the routing of the application.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieves the `Route` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the `Route` instance.

**Example**
```php
use Zuuda\Route;

$route = route::instance();
```
***
#### `GetInstance`
[static] Retrieves the `Route` instance.

**Parameter**
* Has no parameter.

**Return**

Returns the `Route` instance.

**Example**
```php
use Zuuda\Route;

$route = route::getInstance();
```
***
#### `Get`
[static] Makes the `GET` request.

**Parameters**
* `$path:string` - The path url. Required
* `$action:string` - The action function called by route. Required
* `$middlewares:array` - The list of middlewares used in route. Optional

**Return**

Returns the `NULL` value.

**Example 01**
```php
use Zuuda\Route;

route::web(function($route) 
{
  $route::get('/index', function($req, $res) 
  {
    $res->render("welcome.tpl");
  });
});
```
**Example 02**
```php
use Zuuda\Route;

route::web(function($route) 
{
  $route::get('/index', array(
    'Member\Controllers\IndexController', 
    'index'
  ));
});
```
***
#### `Post`
[static] Makes the `POST` request.

**Parameters**
* `$path:string` - The url path. Required
* `$action:callable` - The action function. Required
* `$middlewares:array` - The list of middlewares. Optional

**Return**

Returns the `NULL` value.

**Example 01**
```php
use Zuuda\Route;

route::web(function($route) 
{
  $route::post('/login', function($req, $res) 
  {
    echo $req::usermail();
    echo $req::password();
  });
});
```
**Example 02**
```php
use Zuuda\Route;

route::web(function($route) 
{
  $route::post('/index', array(
    '\Member\Controllers\IndexController', 
    'login'
  ));
});
```
***
#### `Put`
[static] Makes the `PUT` request.

**Parameters**
* `$path:string` - The url path. Required
* `$action:string` - The action function. Required
* `$middlewares:array` - The list of middlewares. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Route;

route::web(function($route) 
{
  $route::put('/blog', function($req, $res) 
  {
    echo $req::mail();
  });
});
```
***
#### `Delete`
[static] Makes the `DELETE` request.

**Parameters**
* `$path:string` - The url path. Required
* `$action:callable` - The action function. Required
* `$middlewares:array` - The list of middlewares. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Route;

route::web(function($route) 
{
  $route::delete('/blog/:id', function($req, $res) 
  {
    if($req::has('id')) 
    {
      echo $req::id();
    }
  });
});
```
***
#### `Web`
[static] Using web routing request.

**Parameter**
* `$router:callable` - The router action. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Route;

route::web(function($route) 
{
  // Your code is here.
});
```
***
#### `Api`
[static] Using the api request.

**Parameter**
* `$router:callable` - The router action. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Route;

route::api(function($route) 
{
  // You code is here.
});
```
***
#### `Group`
[static] Using web routing request with group.

**Parameters**
* `$name:string` - The group name. Required
* `$router:callable` - The router action. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Route;

route::group('user', function($route) 
{
  $route::get('/index', function($req, $res) 
  {
    // Your code is here.
  });
});
```
In the browser, your path is `/user/index`.
***
#### `Share`
[static] Share the data.

**Parameters**
* `$name:string` - The data name. Required
* `$value:any` - The assigned value. Optional

**Return**

Returns the `NULL` value.

**Example 01**
```php
use Zuuda\Route;

route::share('title', "This is the title.");
```
**Example 02**
```php
use Zuuda\Route;

$title = "This is the title.";
route::share(compact('title'));
```
***
#### `Assign`
[static] Assigns the data.

**Parameters**
* `$name:string` - The data name. Required
* `$value:any` - The assigned data. Optional

**Return**

Returns the `NULL` value.

**Example 01**
```php
use Zuuda\Route;

route::assign('title', "This is the title");
```
**Example 02**
```php
use Zuuda\Route;

$greet = "Welcome";
route::assign(compact('greet'));
```
***
#### `Stop`
[static] Stop the routing of web/api.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Route;

route::stop();
```