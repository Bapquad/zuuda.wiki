> *In Zuuda framework, session is extended from PHP native's session. Session helps you store some data during application runtime.*

### Access session
Session started when application start, and access with the `Session` class. For example.
```php
use Zuuda\Session;
...
route::get('/index', function($req, $res) 
{
  // your code is here
  $session_data = session::all();
});
```
In above code, session get all data stored in session.
### Register a session variable
For storing a data in session, first, you should register a session variable like as following example.
```php
function IndexAction() 
{
  session::register('name', "John Paul");
}
```
### Retrieving the session data
For retrieving the session data from a session variable, using the `get($var)` method. For example.
```php
$name = session::get('name');
```
### Destroy the session data
A session variable had destroyed by using unregister method of `Session` class. For example
```php
session::unregister('name');
```