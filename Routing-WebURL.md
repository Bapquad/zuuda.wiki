> *The routing used to specifies the URL request access to the application. Routing can group the URLs into a subpath.*

### Basic URL Routing
The routing includes URL pattern, a function and a middleware, the following example show you a routing to /index URL.
```php
route::get('/index', function($req, $res) 
{
  // your codes ...
});
```
### MVC Routing
The MVC routing accepts an array included a controller and an action. For instance as following.
```php
route::get('/blog/:id', 
  array('BlogControllersIndexController', 'item')
);
```
In the *IndexController.php* file, let's use the `Request` class as following example.
```
use Zuuda\Request;
```
In the item action, let's use the code as following example.
```
function item($id) 
{
  return $this->json('id: '.request::id());
}
```
### Parametters Routing
The routing paremetters contained in request object. For example.
```
route::get('/blog/:id', function($req, $res) 
{
  return $res->json("id: ".$req::id());
});
```
Or
```
route::get('/blog/?id', function($req, $res) 
{
  return $res->json("id: ".$req::id());
});
```
### The routing methods
List of available methods in Route class.
```php
route::get(url, callable);
route::post(url, callable);
route::put(url, callable);
route::delete(url, callable);
```
### CORS routing
The Zuuda PHP Framework provides a method for cors URL routing. For example as following codes.
```
route::api(function($route) 
{
  $route::get('/blog', function($req, $res)
  {
    return $res->json('hello world');
  });
});
```
With the above routing, you can access the url http://localhost:8000/api/blog