> *Hashing in Zuuda framework is presented for how request data encrypt. For example your login password.*

### Configuration
Open the *./config.php* on your project folder, and find to the `ENCRYPT` directory, you will see like that
```php
$configs = array(
  ...
  'ENCRYPT' => array(
    'request' => 'md5', 
    'query' => 'sha1'
  ), 
  ...
);
```
### Retrieving the hash encrypt
With the request hashing use `md5` for encrypt the request data. For example
```php
route::post('/login', function($req, $res) 
{
  $pwd = $req::encrypt('password'); // In this case, it will use md5 encrypt
});
```
With the query hashing use sha1 for encrypt the request data. For example
```php
route::get('/book', function($req, $res) 
{
  $hash = $req::encrypt('code'); // In this case, it will use sha1 encrypt.
});
```