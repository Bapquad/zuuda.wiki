> *TPL is the simple template, TPL view files use the `.tpl` file extension and are most stored in the `./templates` folder.*

### Define a layout template
Zuuda Framework provide you some variable type allow make dynamic layout template such as , and

For example
```html
<html>
<head>
  <title>The page title</title>
</head>
<body>
  <!--@>layout/header.tpl<@-->
  <!--%>content<%-->
  <!--@>layout/footer.tol<@-->
</body>
</html>
```
The code would include the template *./templates/layout/header.tpl* to layout template. The `<--@>path/to/layout<@-->` syntax need the path to static layout.

The code would assign the dynamic template stored in `$content` variable. And the view generator the template like as the following example
```php
view::engineLayout(array('content'=>$template?:"welcome.tpl"));
```