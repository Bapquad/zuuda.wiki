> *Model in Zuuda Framework support MySQL server. This guide show you how to config zuuda works with MySQL Server.*

### Requirements
Before connect successful to the MySQL Server, your system has some requirements as following.

* PDO connector PHP extensions
* Mysqli PHP extensions

### Configuration
As you known, Connecting to database server would done by combining between configs and models. For configs to connect MySQL Server, open the *./config.php* file, and add or fix the `DATASOURCE` directory into following code.
```php
'DATASOURCE' => array(
  'server' => array( 
    'default' => 'myapp', 
    'mysql' => array (
      'driver' => 'mysql', 
      'username' => 'your_username', 
      'password' => 'your_password', 
      'hostname' => 'localhost', 
      'port'     => '3306', 
    ),
  ),
  'myapp' => array(
    'server' => "mysql", 
    'database' => "dbname", 
    'prefix' => "table_prefix"
  ),
);
```
After configs the database connection, now your project can connected to MySQL Server.