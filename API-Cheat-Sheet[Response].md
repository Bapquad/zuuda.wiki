> *Handle the application's response.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieves the instance of `Response`.

**Parameter**
* Has no parameter.

**Return**

Returns the `Response` instance.

**Example**
```php
use Zuuda\Response;

$res = response::instance();
```
***
#### `Location`
[static] Redirect the url.

**Parameter**
* `$url:string` - The directed url. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Response;

response::location(base('/'));
```
***
#### `Redirect`
[static] Redirect to the url.

**Parameter**
* `$url:string` - The directed url. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Response;
response::redirect(base('/'));
```
***
#### `Goto`
[static] Goto the url.

**Parameter**
* `$url:string` - The directed url. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Response;

response::goto(base('/'));
```
***
#### `Back`
[static] Redirect to back history.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Response;

response::back();
```
***
#### `Cors`
[static] Makes the response with CORS.

**Parameter**
* Has no parameter.

**Return**

Returns the `Response` instance.

**Example**
```php
use Zuuda\Response;

response::cors();
```
***
#### `With`
[static] Set template or assign the variables.

**Parameter**
* `$data:any` - The assigned data. Required

**Return**

Returns the `Response` instance.

**Example**
```php
use Zuuda\Response;

// Assign a data
response::with(array('title', "This is the title."));

// Title assign
$title = "This is the title.";
response::with(compact('title'));

// Assign a template
response::with('template.tpl');
```
***
#### `Json`
[static] Makes the json view from data.

**Parameter**
* `$data:array` - The data for output with JSON. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Respopnse;

response::json(array(
  'status' => 1
));
```
***
#### `Render`
[static] Render the page.

**Parameter**
* `$template:string` - The template path. Required
* `$args:array` - The list of variables assigned to template. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Response;

class IndexController extends Controller
{
  function IndexAction() 
  {
    response::render('welcome.tpl', array('greet' => "Hello world."));
  }
}
```