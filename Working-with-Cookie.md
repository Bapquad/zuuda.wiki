> *Cookie in Zuuda framework would store data in the PHP native's cookie object. Cookie's expire has hold until after 30 days.*

### Access cookie data
Cookie stored data on local computer with 30 days, and all stored data can access by using `all()` method.

For example,
```php
use Zuuda\Cookie;
...
route::get('/index', function($req, $res) 
{
  $data = cookie::all();
});
...
```
### Store the data into the cookie
Cookie allow you store the data into the cookie by using register method. For example
```php
cookie::register('name', 'John Paul');
```
### Retrieving data from cookie variable
Cookie allow you get the data stored in cookie from a cookie variable. For example
```php
cookie::get('name');
```
### Remove the cookie data variable
Cookie allow you delete the data stored in cookie from a cookie variable. For example
```php
cookie::unregister('name');
```