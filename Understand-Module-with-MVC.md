> *The module is used to store the source of the application, it's contain the controllers, models, views, and blocks.*

Additional, Module MVC is also a place contains application's source such as middlewares, helpers, controllers, views, and models.

### Define a module
In Zuuda framework, you can define a module easily by create a folder contains the following folder structure.
```
|-/Admin
  |-/Controllers
  |-/Models
  |-/Views
  |-/Blocks
```
So that, you created the module named `Admin` for your application.

### Controller
Controllers in Zuuda is used to handle way your application actions, A controller contains the actions called by a HTTP request.

#### Make a controller
The created controller is usually extended by `Controller` class. The controller is defined by adding postfix Controller in class name,
```php
use Zuuda\Controller;
class IndexController extends Controller 
{
  function __construct()
  {
    // Your code is here
  }
}
```
Like as a class, any controller is have a constructor also.

#### The function action
In the controller, actions is defined by adding postfix `Action` to function name, For example.
```php
function IndexAction() 
{
  // Your code is here
}
```
The action called via url HTTP request.

#### Share the data
The controller can share the data into template view with following sharing methods
```php
function IndexAction() 
{
  $this->share(compact('data'));
  $this->assign(compact('data'));
  $this->set(compact('data'));
}
```
The controller assigned the data to view object, before the view of controller render the template.

#### Render the template
The controller render the template.
```php
function IndexAction() 
{
  $this->render('welcome.tpl');
}
```
If controller isn't render the template, controller's view object would render the default template.
### Model
Model is place stored data, Model in Zuuda can fetch data like as a service. A controller would be provided a default model.

#### Introduction
Model is a central component of the pattern. It contains the application's dynamic data structure. Model directly manages the data, logic, and rules of the application.

#### Make a Model
A model is defined by extending from `Model` class like as following example.
```php
use Zuuda\Model
class IndexModel extends Model
{
  // Your code is here
}
```
The model class has same named with file name model.
#### The abstract model
A model is abstract wouldn't have any data or logic and rules in there.
```php
class IndexModel
{
  var $abstract = true;
}
```
For make abstract model by using property `$abstract` with `true` value.
### View
View displays the information by render data with template. Renderer usually actions like as chart, diagram or table.

#### Introduction
In Zuuda framework, view handles how the output is display such as diagram, chart and table or data list. Multiple view of same information are possible.

#### Define view class
The view is defined by extending with `View` class like as following code.
```php
use Zuuda\View;
class IndexView extends View
{
  // your code is here...
}
```
The view allowed you specifies the default renderer engine.
#### Specifies default renderer
The view renderer is a public function like as following example.
```php
public function render($template, $agrs) 
{
  // your code is here...
  $this->renderLayout($args);
}
```
The renderer can set template for generator, the generator is made by `EngineLayout` method or `SetTemplate` method.
#### Using the `EngineLayout` method
When use the `engineLayout` method, the view need a layout template has named `main.tpl`
```php
public function render($template=NULL, $args=NULL) 
{
  $this->engineLayout(array(
    'content'=>$template?:'welcome.tpl'
  ));
}
```
The layout template is stored in `./templates/layout/main.tpl` file.
#### Using the `LoadLayout` method
When use the `loadLayout` method, the view need a two layout template such as `header.tpl` and `footer.tpl`
```php
public function render($template, $agrs)
{
  $this->loadLayout();
  $this->setTemplate($template?:'welcome.tpl'); 
}
```
Two template is stored in `./templates/layout/header.tpl` file and `./templates/layout/footer.tpl` file.

The `loadLayout` method would loaded the header layout and footer layout to renderer engine.
#### Rendering the layout
For rendering the layout and template from view class by using `renderLayout` method. For example.
```php
public function render($template, $args)
{
  ...
  $this->renderLayout($args);
}
```
View can action before rendering the template. It works belong action in the controller.
#### Defines render action
If in the controller has the action named `IndexAction`, in the view the render action has named `IndexRender`. For example
```php
public function IndexRender() 
{
  // your code is here
}
```
Before perform the render function in `View` class, the action render would triggered.

### Block
The block is the portable view which appears in multiple templates. The block can action like as component such as slideshows or ads banner, etc...
#### Introduction
The block hooked by templates, but before rendered by the templates, it had called and assigned by controllers.
#### How to define a block
Typically, the block created in *Blocks* folder with the following example code.
```php
use Zuuda\Block;
class MenuBlock extends Block 
{
  // your code is here
}
```
The created block is in above code, the name of block added by postfix `Block`.
#### Assign the block into the view
Before a block rendered in the template, it need to assigned by the controllers. For example.
```php
// file: IndexController.php
use Blocks\MenuBlock;
...
function IndexAction() 
{
  ...
  $menu = new MenuBlock();
  $this->share(compact('menu')); 
}
```
The block would be rendered like as following example.
```php
<!-- file: welcome.tpl -->
...
<div class="menu"><?php $this->render($menu) ?></div>
```
The block is stored in the `$menu` variable, and the view would render the block with render method.

#### Rendering the block
Each of the block provided the render method for display the block on the template. For example.
```php
<!-- file: welcome.tpl -->
...
<div class="menu"><?php $menu->render() ?></div>
```
Typically, the block has whatever two method of rendering in the templates. The block have a template, it's stored in *./templates/block* folder.

Before create the block templates, let's make folder block template, this folder has same named with `Block` name. In this case the folder would has named `MenuBlock`.
```php
<!-- file: ./templates/layout/MenuBlock/template.tpl -->
<div class="menu-block">
  <ul>
    <li>Menu Item #1</li>
    <li>Menu Item #2</li>
    <li>Menu Item #3</li>
  </ul>
</div>
```