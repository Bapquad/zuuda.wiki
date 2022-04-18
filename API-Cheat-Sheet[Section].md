> *Handle the blocks of the application.*

This is the abstract class, it's need to be extended by another class.

**Parameter**
* Has no parameter.

***
### Methods
#### `Assign`
[non-static] Assign the data.

**Parameters**
* `$name:string` - The data name. Required
* `$value:any` - The data value. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->assign('title', "The utility v3");
    $greet = "Hello world!";
    $this->assign(compact('greet'));
  }
}
```
***
#### `Share`
[non-static] Assigning the data.

**Parameters**
* `$name:string` - The data name. Required
* `$value:any` - The assigned data. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->share('title', "This is the title");
    $greet = "Hello world";
    $this->share(compact('greet'));
  }
}
```
***
#### `Set`
[non-static] Assigning the data.


**Parameter**
* `$name:string` - The data name. Required
* `$value:any` - The assigned data. Optional

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->set('title', "This is the title"); 
    $greet = "Hello world"; 
    $this->set(compact('greet'));
  }
}
```
***
#### `SetTitle`
[non-static] Assigns the title variable.

**Parameter**
* `$title:string` - The value string presents the block title. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $title = "This is utility block";
    $this->set(compact('title'));

    // Or using setTitle.
    $this->setTitle($title); 
  }
}
```
***
#### `SetName`
[non-static] Set the block name.

**Parameter**
* `$name:string` - The block name. Required

**Return**

Returns the `Section` instance.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct()
  {
    $this->setName('Utility Block');
  }
}
```
***
#### `GetName`
[non-static] Retrieves the name of block.

**Parameter**
* Has no parameter.

**Return**

Returns the name of block.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $name = $this->getName();
    echo $name;
  }
}
```
***
#### `SetTemplate`
[non-static] Set block's template would be rendered.

**Parameter**
* `$path:string` - The path of template. Required

**Return**

Returns the `Section` instance.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct()
  {
    $this->setTemplete('list.tpl');
  }
}
```
***
#### `Render`
[non-static] Render the block.

**Parameter**
* Has no parameter.

**Return**

Returns the `Block` instance.

**Example**
```php
use Blocks\UtilityBlock;

$block = new UtilityBlock;
$block->render();
```
***
#### `PreloadMeta`
[non-static] Preload the head meta.

**Parameter**
* `$meta_tag:string` - The html metatag. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct()
  {
    $this->preloadMeta('<meta name="..."/>');
  }
}
```
***
#### `PreloadHtml`
[non-static] Preload the html string.

**Parameter**
* `$html_tag:string` - The html string. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->preloadHtml('<div></div>');
  }
}
```
***
#### `PreloadCss`
[non-static] Preload css style path.

**Parameter**
* `$path:string` - The path of css file. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->preloadCss('utility.css');
  }
}
```
The css file stored in *./skin/css* folder.
***
#### `PreloadJs`
[non-static] Preload the JS files.

**Parameter**
* `$path:string` - The path of JS file. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct()
  {
    $this->preloadJs('utility.js');
  }
}
```
The JS files is stored in *./js* folder.
***
#### `RequireJs`
[non-static] Require the javascript file into page.

**Parameter**
* `$path:string` - The path of JS file. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->requireJs('utility.js');
  }
}
```
***
#### `IncludeHtml`
[non-static] Include html string.

**Parameter**
* `$html_tag:string` - The html string. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->includeHtml('<div>...</div>');
  }
}
```
***
#### `IncludeMeta`
[non-static] Include meta tag.

**Parameter**
* `$meta_tag:string` - The meta tag. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct()
  {
    $this->includeMeta('<meta name="..."/>');
  }
}
```
***
#### `IncludeCss`
[non-static] Include css file.

**Parameter**
* `$path:string` - The style path. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct() 
  {
    $this->includeCss('utility.css');
  }
}
```
***
#### `IncludeJs`
[non-static] Inlcude the javascript file.

**Parameter**
* `$path:string` - The path of JS file. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Section;

class UtilityBlock extends Section
{
  function __construct()
  {
    $this->includeJs('utility.js');
  }
}
```