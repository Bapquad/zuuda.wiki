> *After you request an URL to server, the middleware would be triggered for filtering this request before accessing into application.*

### Introduction
Middleware in Zuuda PHP Framework is a function handle running between HTTP request and application. In a request can applied by more than one middleware.

**How to use**

The middleware can applied into the request as following example.
```php
use Middlewares\Member as Auth;
...
route::get($url, function($req, $res)
{
  return $res->json('hello world');
}, [auth::class]);
```
### Make a middleware
This guide show you how to make a middleware.
```php
namespace Middlewares;
class Member 
{
  static function handle($req, $res) 
  {
    // Your code is here ...
    return self::class;
  }
}
```
Middlewares used with `Route` class only.