> *Handle the actions of the application.*

**Parameter**
* Has no parameter.

***
### Methods
#### `IncludeMeta`
[non-static] Include the meta head into the page.

**Parameter**
* `$meta_tag:string` - The string is present the meta tag. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
  function IndexAction() 
  {
    $this->includeMeta('<meta charset="UTF-8">');
  }
}
```
***
#### `IncludeHtml`
[non-static] Include the HTML into the head of the page.

**Parameter**
* `$html_tag:string` - The string is present the html tag. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->includeHtml('<meta charset="UTF-8">');
  }
}
```
***
#### `IncludeCss`
[non-static] Include the css into the page.

**Parameter**
* `$style:string` - The path string present the style file. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->includeCss('style');
  }
}
```
The style was included has named that *style.css*, you can declare the name of file only. You must be skip the extension (*.css*). The style file is in *./skin/css* folder.
***
#### `IncludeJs`
[non-static] Include the js file into the page.

**Parameter**
* `$script_name:string` - The name is present the script file path. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->includeJs('script');
  }
}
```
The included file is in the end of page. You can skip the file extension (*.js*), the script file is in the *./js* folder.
***
#### `PreloadCss`
[non-static] Preload the css file into the page.

**Parameter**
* `$style_name:string` - The name of the style file. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->preloadCss('style');
  }
}
```
The style name can skip the extension (*.css*). The style file is in *./skin/css* folder.
***
#### `PreloadJs`
[non-static] Preload the javascript into the page.

**Parameter**
* `$script_name:string` - The string path of the script name. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->preloadJs('script');
  }
}
```
The script file can skip the extension (*.js*), the script file is in *./js* folder. This file had included into the head of the page.
***
#### `RequireJs`
[non-static] Require the javascript file into the head page.

**Parameter**
* `$script_name:string` - The string path of the script. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->requireJs('script');
  }
}
```
The script can skip the extension (*.js*), the script is in *./js* folder.
***
#### `Computed`
[non-static] Execute the method of controller.

**Parameters**
* `$method_name:string` - The string is present name of the method. Required
* `$params:array` - The array contains the stored parameters of the method. Required

**Return**

Returns result of executing of controller's method.

**Example**
```php
class ExampleController extends Controller
{
  private function greet($string)
  {
    echo $string;
  }
  function IndexAction($name) 
  {
    $greet = "Hello world!";
    $this->computed($name, array($greet));
  }
}
```
The parameter array maybe an empty array if the method hasn't parameter.
***
#### `Use`
[non-static] Use a middleware.

**Parameter**
* `$middleware:list` - The string is present the name of middleware. Required

**Return**

Returns the middleware class name.

**Example**
```php
use Middlewares\Auth as Member;
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->use(member::class);
  }
}
```
If you have many the middlewares, let's use following example.
```php
use Middleware\Auth as Member;
use Middleware\Language as Lang;
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->use(member::class, lang::class);
  }
}
```
***
#### `Map`
[non-static] Execute array map with a controller method.

**Parameters**
* `$map_name:string` - The string is present the name of `map` method. Required
* `$data:array` - The data array need to mapping. Required

**Return**

Returns the result of executing array map.

**Example**
```php
class IndexController extends Controller
{
  private function fetch($item) 
  {
    return $item['x'] + $item['y'];
  }
  function IndexAction() 
  {
    $data = array(
      '01' => ['x'=>1, 'y'=>2], 
      '02' => ['x'=>3, 'y'=>4], 
    );
    $rs = $this->map('fetch', $data);
    print_r($rs);
  }
}
```
***
#### `__()`
[non-static] Assign the data into the response.

**Parameters**
* `$name:string` - The string is present the name of assigned data. Required
* `$data:any` - The data want to assign to the response. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->__('item', array('greet'=>"hello world"));
  }
}
```
You can use with the native `compact` PHP function like as following example.
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $item = array('greet'=>"Hello world!");
    $this->__(compact('item'));
  }
}
```
***
#### `Set`
[non-static] Assign the data to the response.

**Parameters**
* `$name:string` - The string is present the name of data. Required
* `$data:any` - The data want to assign the response. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->set('greet', 'Hello world!');
  }
}
```
You can use the native `compact` PHP function to assign the data.
***
#### `Assign`
[non-static] Assign the data to the response.

**Parameters**
* `$name:string` - The string is present the name of data. Required
* `$data:any` - The data want to assign to the response. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends COntroller
{
  function IndexAction() 
  {
    $this->assign('greet', "Hello world!");
  }
}
```
You can use with the native `compact` PHP function like as following example.
```php
function IndexAction
{
  $item = "Hello world!";
  $this->assign(compact('item'));
}
```
***
#### `Share`
[non-static] Assign the data to the response.

**Parameters**
* `$name:string` - The string is present the name of data. Required
* `$data:any` - The data want to share to response. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->share('greet', "Hello world!");
  }
}
```
You can use with the native `compact` PHP function like as following example.
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $greet = "Hello world!";
    $this->share(compact('greet'));
  }
}
```
***
#### `Cors`
[non-static] Attach the response with cors.

**Parameter**
* Has no parameter.

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->cors()->json(array(
      'status' => 1
    ));
  }
}
```
***
#### `Download`
[non-static] Download the file from `FileLoader`.

**Parameters**
* `$file:FileLoader` - The `FileLoader` instance. Required
* `File_path:string` - The string is present the path of file. Required

**Return**

Returns the `Controller` instance.

**Example**
```php
use Zuuda\FileLoader;

class ExampleController extends Controller
{
  function IndexAction() 
  {
    $file = new FileLoader;
    $this->download($file, './media/image.jpg');
  }
}
```
***
#### `Json`
[non-static] Output the data to json.

**Parameter**
* `$data:any` - The data want to output with json view.

**Return**

Returns the `Controller` instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->json(array(
      'status' => 1
    ));
  }
}
```
***
#### `Render`
[non-static] Render the default view.

**Parameters**
* `$template:string` - The template you want to render. Optional
* `$args:array` - The variable arguments want to assign into the response. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
class ExampleController extends Controller
{
  function ContactAction() 
  {
    $this->render('contact.tpl', array('greet'=>"Hello world!"));
  }
}
```
***
#### `CustomRender`
[non-static] Render with the custom renderer of the view.

**Parameters**
* `$name:string` - The string is present the name of renderer. Required
* `$args:array` - The variable arguments want to share to the response. Optional

**Return**

Returns the NULL value

**Example**

In the view class file.
```php
class ExampleView extends View 
{
  function RenderJson() 
  {
    $this->loadLayout();
    $this->renderLayout('contact.tpl');
  }
}
```
And in the controller class file we would code like as following example
```php
class ExampleController extends Controller
{
  function ContactAction() 
  {
    return $this->customRender('RenderJson');
  }
}
```
***
#### `RenderWith`
[non-static] Render the template with custom renderer of the view.

**Parameters**
* `$name:string` - The name of renderer. Required
* `$data:array` - The variable arguments want to share to response. Optional

Alias of the `CustomRender` method.

**Return**

Returns the `NULL` value.

**Example**

In the view class file.
```php
class ExampleView extends View
{
  function RenderJson() 
  {
    $this->loadLayout();
    $this->renderLayout('json.tpl');
  }
}
```
And in the controller class file.
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->renderWith('RenderJson');
  }
}
```
***
#### `RenderBy`
[non-static] Render the template with the renderer of the view.

**Parameters**
* `$name:string` - The name of the renderer of view. Required
* `$data:array` - The variable arguments want to assign to response. Optional

Alias of `CustomRender` method.

**Return**

Returns the `NULL` value.

**Example**

In the view class file.
```php
class ExampleView extends View
{
  function RenderJson() 
  {
    $this->loadLayout(); 
    $this->renderLayout('json.tpl');
  }
}
```
In the controller class file.
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->renderBy('RenderJson');
  }
}
```
***
#### `Renderer`
[non-static] Get the renderer of Router.

**Parameter**
* Has no parameter.

**Notes**

*This method call only with Response object of route.*

**Return**

Returns the `RouteView` instance.

**Example**

In a route file.
```php
$route::get("/path", function($request, $response) 
{
  ...

  $response->renderer()
    ->flayout("win.footer.tpl")
    ->render("content.tpl");
});
```