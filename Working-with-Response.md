> *`Response` class like as the controller of the application, it used to assign data, and view these data via the renderer.*

### Introduction
The response used to share the data into view, and render the template of the view.
```php
route::get('/index', function($req, $res) 
{
  $first_name = $req::first_name();
  $last_name = $req::last_name(); 
  $user_name = $first_name.' '.$last_name;
  $res->share(compact("user_name")); 
  $res->render("welcome.tpl");
});
```
The response action like as the controller in module. `Response` can assign the data and render with a template or a json result.

### Assign the data into renderer
The response can share the data in the closure to the renderer, using following example code.
```php
$response->share(compact('data'));
```
Or using assign method.
```php
$response->assign(compact('data'));
```
Or using set method.
```php
$response->set(compact('data'));
```
The response set the data into the view before the view extracts these data to the view template.

### Rendering with a template
The response can render data with a template, the template usually stored in templates folder.

For example.
```php
$response->render('welcome.tpl');
```
In above code, the `welcome.tpl` file is a template file, and it's stored in `templates` folder.

### Rendering into a json result
The response can render data into a json format. For example.
```php
$result = array('status'=>1, 'data'=>'OK');
$response->json($result);
```