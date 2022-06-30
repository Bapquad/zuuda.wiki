> *Handle the application's view.*

**Parameter**
* Has no parameter.

***
### Methods
#### `CustomAsset`
[non-static] Include the custom asset.

**Parameter**
* Has no parameter.

**Return**

Returns the `View` instance.

**Example**

In the template file. `$this` is the view object.
```php
<html>
...
<body>
<?php $this->customAsset() ?>
</body>
</html>
```
***
#### `PreloadAsset`
[non-static] Pre-load the asset.

**Parameter**
* Has no parameter.

**Return**

Returns the `View` instance.

**Example**

In the template file.
```php
<html>
<head>
<?php $this->preloadAsset() ?>
</head>
...
</html>
```
***
#### `PreloadMeta`
[non-static] Pre-load the meta.

**Parameter**
* `$meta_tag:string` - The HTML meta-tag string. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function __construct() 
  {
    $this->preloadMeta("<meta name="..."/>");
  }
}
```
***
#### `PreloadHtml`
[non-static] Load html tag into head.

**Parameter**
* `$html_tag:string` - The HTML tag to be loaded. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function __construct() 
  {
    $this->preloadHtml('<div>...</div>');
  }
}
```
***
#### `PreloadStyle`
[non-static] Load style into the head.

**Parameter**
* `$path:string` - The style path skipped the *.css* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->preloadStyle('style');
  }
}
```
The style path in *./skin/css* folder. It's path would be *./skin/css/style.css*.
***
#### `PreloadScript`
[non-static] Load script to the head.

**Parameter**
* `$path:string` - The path string skipped the *.js* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->preloadScript('script');
  }
}
```
The script file in *./js* folder. So that it's path would be *./js/script.js*.
***
#### `PreloadTag`
[non-static] Load HTML tag into the head.

**Parameter**
* `$html_tag:string` - The HTML tag. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->preloadTag('<div>...</div>');
  }
}
```
***
#### `PreloadCss`
[non-static] Load css style into head.

**Parameter**
* `$path:string` - The style path skipped the *.css* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->preloadCss('style');
  }
}
```
The css style in the *./skin/css* folder. So that it's path would be *./skin/css/style.css*.
***
#### `PreloadJs`
[non-static] Load javascript into head.

**Parameter**
* `$path:string` - The javascript path skipped *.js* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->preloadJs('script');
  }
}
```
The javascript files is in *./js* folder. So that it's path would be *./js/script.js*.
***
#### `RequireJs`
[non-static] Load javascript to the head.

**Parameter**
* `$path:string` - The javascript path is skipped *.js* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->requireJs('script');
  }
}
```
The script is in *./js* folder. It's path would be *./js/script.js*.
***
#### `ContentHtml`
[non-static] Load the html tag to body.

**Parameter**
* `$html_tag:string` - The HTML tag. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->contentHtml('<div>...</div>');
  }
}
```
***
#### `ContentStyle`
[non-static] Load style to the head.

**Parameter**
* `$path:string` - The path is skipped *.css* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->contentStyle('style');
  }
}
```
The style is in *./skin/css* folder. It's path would be *./skin/css/style.css*.
***
#### `ContentScript`
[non-staic] Load script to body.

**Parameter**
* `$path:string` - The string is skipped *.js* extension.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->contentScript('script');
  }
}
```
The scipt file is in *./js* folder. It's path would be *./js/script.js*.
***
#### `IncludeMeta`
[non-static] Include the meta to head.

**Parameter**
* `$html_tag:string` - The html tag. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->includeMeta('<meta name="..."/>');
  }
}
```
***
#### `IncludeHtml`
[non-static] Include the HTML tag to body.

**Parameter**
* `$html_tag:string` - The HTML tag. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->includeHtml('<div>...</div>');
  }
}
```
***
#### `IncludeStyle`
[non-static] Include style to head.

**Parameter**
* `$path:string` - The path is skipped *.css* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->includeStyle('style');
  }
}
```
The style file is in *./skin/css* folder. It's path would be *./skin/css/style.css*.
***
#### `IncludeScript`
[non-static] Include the script to body.

**Parameter**
* `$path:string` - The path is skipped *.js* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->includeScript('scipt');
  }
}
```
The path is in *./js* folder. It's path would be *./js/script.js*.
***
#### `IncludeTag`
[non-static] Include the html to body.

**Parameter**
* `$html_tag:string` - The HTML tag. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->includeTag('<div>...</div>');
  }
}
```
***
#### `IncludeCss`
[non-static] Inlcude the css to the head.

**Parameter**
* `$path:string` - The path is skipped *.css* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->includeCss('style');
  }
}
```
***
#### `IncludeJs`
[non-static] include the javascript.

**Parameter**
* `$path:string` - The path is skipped *.js* extension. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->includeJs('script');
  }
}
```
The file is in *./js* folder. It's path would be *./js/script.js*.
***
#### `Assign`
[non-static] Assign the data to template.

**Parameter**
* `$name:string` - The variable name. Required
* `$data:any` - The variable data. Required

**Render**

Renders the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->assign('greet', "Hello world!");
  }
}
```
***
#### `Set`
[non-static] Set the variable data.

**Parameter**
* `$name:string` - The variable name. Required
* `$data:any` - The variable data. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->set('greet', "Hello world!");
  }
}
```
***
#### `Share`
[non-static] Assign the data variable.

**Parameter**
* `$name:string` - The variable name. Required
* `$data:any` - The variable data. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->share('greet', "Hello world!");
  }
}
```
***
#### `Get`
[non-static] Get the data of variable.

**Parameter**
* `$name:string` - The variable name. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    echo $this->get('greet');
  }
}
```
***
#### `Json`
[non-static] Make json or retrieves the json string.

**Parameter**
* `$data:any` - The data to be converted. Required

**Return**

Returns JSON string or data array.

**Example**

In the `View` class file.
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $json = '{"name":"John", "age":31}';
    $user = $this->json($json);
    $result = array('status' => 1);
    $this->assign(compact('result'));
  }
}
```
In the template file.
```php
<?php $this->json($result) ?>
```
***
#### `HtmlJson`
[non-static] Get JSON string with html tag.

**Parameter**
* `$data:array` - The data array. Required

**Return**

Returns the JSON with html tag.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->htmlJson(array('item' => "<li>Item 1</li>"));
  }
}
```
***
#### `SetHeaderLayout`
[non-static] Setup header layout.

**Parameter**
* `$path:string` - The path of header layout. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->setHeaderLayout("header.tpl");
  }
}
```
The `header.tpl` file must be in the `./templates/layout` directory.
***
#### `SetFooterLayout`
[non-static] Setup the footer layout.

**Parameter**
* `$path:string` - The footer path. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->setFooterLayout("footer.tpl");
  }
}
```
The template `footer.tpl` is in `./templates/layout` directory.
***
#### `SetMainLayout`
[non-static] Setup main layout.

**Parameter**
* `$path:string` - The path string. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->setMainLayout("main.tpl");
  }
}
```
The `main.tpl` is in the `./templates/layout` directory.
***
#### `EngineLayout`
[non-static] Generate the dynamic layout.

**Parameter**
* `$data:array` - The list of template variables. Required
* `$args:array` - The arguments to be assigned. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View; 

class IndexView extends View
{
  function Render($template, $args=NULL)
  {
    $template_data = array(
      'content' => $template ?: "welcome.tpl";
    );
    $this->engineLayout($template_data, $args);
  }
}
```
***
#### `RenderLayout`
[non-static] Render the layout template.

**Parameter**
* `$args:array` - The list of data variables. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function Render($template, $args) 
  {
    $this->renderLayout($args);
  }
}
```
***
#### `RenderBlock`
[non-static] Render the block.

**Parameter**
* `$name:block` - The block variable name. Required
* `$args:array` - The arguments of data assigned to block. Required

**Return**

Returns the `View` instance.

**Example**
```php
<?php $this->renderBlock($utility, $data) ?>
```
***
#### `Include`
[non-static] Include the template.

**Parameter**
* `$path:string` - The template path. Required

**Return**

Returns the `View` instance.

**Example**
```php
<?php $this->include("menu.tpl") ?>
```
The template file is in *./templates* folder. It's path would be *./templates/menu.tpl*.
***
#### `SetTemplate`
[non-static] Setup the content template.

**Parameter**
* `$template:string` - The path template string. Required

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function Render($template, $args) 
  {
    $this->setTemplate($template);
  }
}
```
***
#### `LoadLayout`
[non-static] Load the layout.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function Render($template, $args=NULL) 
  {
    $this->loadLayout();
    $this->setTemplate($template);
    $this->renderLayout($args);
  }
}
```
***
#### `Display`
[non-static] Display the block.

**Parameter**
* `$block_name:string` - The block name. Required

**Return**

Returns the `View` instance.

**Example**

In the template layout use.
```php
<?php $this->display('utility') ?>
```
Or use
```php
<?php $utility->render() ?>
```
***
#### `Equip`
[non-static] Display the block.

**Parameter**
* Has no parameter.

**Return**

Returns the `View` instance.

**Example**

In the template use.
```php
<?php $this->equip('utility') ?>
```
Or use
```php
<?php $utility->render() ?>
```
***
#### `JsonLayout`
[non-static] Make json layout for render data.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function Json($args=NULL) 
  {
    $this->jsonLayout($args);
    $this->renderJson();
  }
}
```
***
#### `IsJson`
[non-static] Check the output whether it is JSON output or not.

**Parameter**
* Has no parameter.

**Return**

Returns the boolean value.

**Example**
```php
use Zuuda\View; 

class IndexView extends View
{
  function Render($template=NULL, $args=NULL) 
  {
    if($this->isJson()) 
    {
      $this->renderJson();
    }
  }
}
```
***
#### `DisplayJson`
[non-static] Display JSON layout.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\View; 

class IndexView extends View
{
  function Json($data) 
  {
    $this->jsonLayout($data);
    $this->displayJson();
  }
}
```
***
#### `OutputJson`
[non-static] Output layout JSON data.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\View; 

class IndexView extends View
{
  function Json($data) 
  {
    $this->jsonLayout($data);
    $this->outputJson();
  }
}
```
***
#### `RenderJson`
[non-static] Render the json.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\View; 

class IndexView extends View
{
  function Json($data) 
  {
    $this->jsonLayout($data);
    $this->renderJson();
  }
}
```
***
#### `PrintJson`
[non-static] Print JSON output.

**Parameter**
* Has no parameter.

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\View; 

class IndexView extends View
{
  function Json($data) 
  {
    $this->jsonLayout($data);
    $this->printJson();
  }
}
```
***
#### `HeaderLayout`
[non-static] Setup header layout.

**Parameter**
* `$path:string` - The path of header layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->headerLayout("header.tpl");
  }
}
```
The *header.tpl* file must be in the *./templates/layout* directory.
***
#### `HeadLayout`
[non-static] Setup header layout.

**Parameter**
* `$path:string` - The path of header layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->headLayout("header.tpl");
  }
}
```
The *header.tpl* file must be in the *./templates/layout* directory.
***
#### `HLayout`
[non-static] Setup header layout.

**Parameter**
* `$path:string` - The path of header layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->hLayout("header.tpl");
  }
}
```
The *header.tpl* file must be in the *./templates/layout* directory.
***
#### `FooterLayout`
[non-static] Setup the footer layout.

**Parameter**
* `$path:string` - The path of footer layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->footerLayout("footer.tpl");
  }
}
```
The *footer.tpl* file must be in the *./templates/layout* directory.
***
#### `FootLayout`
[non-static] Setup the footer layout.

**Parameter**
* `$path:string` - The path of footer layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->footLayout("footer.tpl");
  }
}
```
The *footer.tpl* file must be in the *./templates/layout* directory.
***
#### `FLayout`
[non-static] Setup the footer layout.

**Parameter**
* `$path:string` - The path of footer layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender() 
  {
    $this->fLayout("footer.tpl");
  }
}
```
The *footer.tpl* file must be in the *./templates/layout* directory.
***
#### `MainLayout`
[non-static] Setup main layout.

**Parameter**
* `$path:string` - The path of main layout. Required.

**Return**

Returns the `View` instance.

**Example**
```php
use Zuuda\View;

class IndexView extends View
{
  function IndexRender()
  {
    $this->mainLayout("main.tpl");
  }
}
```
The *main.tpl* file must be in the *./templates/layout* directory.