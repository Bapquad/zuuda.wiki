> *The request contains the data of the URL request, You can retrieve and manipulate these data.*

### Introduction
The `Request` class contains data in HTTP request. The HTTP request in routing request has two roles, with the `POST` method, it's get data from `Request` class, while with the `GET` method, it's get data from `Query` class. But in the MVC Moduled mode, HTTP request can work as `Request` class only.

### Request in closure route
The request input data in route accessed with the route closure function as following example.
```php
route::get($url, function($req, $res)
{
  return $res->json($req::has('input')?'Has input':'Not has input');
});
```
In the above code, the `Request` work as `Query` class because the route running with `GET` method. and the request checks has input data.

### Retrieving the request data input
For receiving all request data, using the following example code.
```php
request::all();
```
For retrieving the input data from request, using the following example code.
```php
$email = request::email();
```
The above code can used for accessing input data in `Query` class, if using the closure routing way.

### Determining the existed input data
When you want to check the input data has exists in request input data, using the following example code.
```php
request::has('upload');
```
In above code, checks the form has `upload` input send to http request route.