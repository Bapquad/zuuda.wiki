> *In this content show you how to understand the folder structure in Zuuda PHP Framework.*

```
./blog (The project root folder)
|-/bin
|-/cache
|-/comsite
|-/menu
  |-/start
  |-/update
|-/js
|-/locates
|-/modules
  |-/controllers
  |-/model
  |-/view
|-/skin
  |-/css
  |-/img
|-/templates
|-/tmp
  |-/logs
  |-/cache
    |-/templates
    |-/layout
|-/autoload.php
|-/bootstrap.php
|-/composer.json
|-/config.php
|-/routes.php
|-/server.php
|-/symbol.php
|-/zuuda
```
The *bin* folder contains the binary file for console zuuda commands.

The *js* folder contains the javascript file for the website project.

The *locates* folder contains the translating files.

The *modules* folder contains the application modules sources.

The *skin* folder contains the style and the image of web application.

The *templates* contains the templated files of web application.

The *tmp* contains the logs and the cached files of web application.

### The *modules* directory
The modules folder contains application's module sources such as Middlewares, Controllers, Models, Views, Repository. For example, you want to create the `Admin` module, in the modules folder, let's create folder named *Admin*, and inside the *Admin* folder have the following structure.
```
...
|-/modules
  |-/Admin
    |-/Controllers
    |-/Models
    |-/Blocks
    |-/Views
...
```