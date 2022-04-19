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
So that, you created the module named Admin for your application.

### Controller
Controllers in Zuuda is used to handle way your application actions, A controller contains the actions called by a HTTP request.

#### Make a controller
The created controller is usually extended by Controller class. The controller is defined by adding postfix Controller in class name,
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
In the controller, actions is defined by adding postfix Action to function name, For example.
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