> *Zuuda framework is support MongoDB Server, This guide show you how to config zuuda works with MongoDB Server.*

### Requirements
Before you connect successfully into MongoDB server, your system require installation of the mongodb Php extension.

* MongoDB PHP extension

### Configuration
Zuuda Framework connect to MongoDB with the config of `DATASOURCE` directory like as following code.
```php
$configs = array(
  ...
  'DATASOURCE' => array(
    'server' => array(
      'default'	=> 'appdb', 
      'mongodb' => array(
        'driver'=> 'mongodb', 
        'authsource'=> 'admin', 
        'username' => 'your_username', 
        'password' => 'your_password', 
        'hostname' => 'localhost', 
        'port' => '27017', 
      ), 
    ), 
    'appdb' => array(
      'server'	=> 'mongodb', 
      'database' => 'dbname', 
      'prefix' => 'collection_prefix'
    ), 
  ), 
  ...
);
```