> *In Zuuda Framework working with data through database. Model class help you list items, create, save and delete data item.*

### Introduction
For working with database in Zuuda framework, you need to understand some configs for connection to database.
Database config is set in the *./config.php* file. It used the key named `DATASOURCE`.
Under the data source config has a static config, it is server config, and next after it would be database configs.

You can learn more about working with database in Zuuda Framework.
* [**MySQL Server**](https://github.com/Bapquad/zuuda/wiki/Mysql-Server)
* [**PostgreSQL Server**](https://github.com/Bapquad/zuuda/wiki/PostgreSQL-Server)
* [**SQLite Server**](https://github.com/Bapquad/zuuda/wiki/SQLite-Server)
* [**MongoDB Server**](https://github.com/Bapquad/zuuda/wiki/MongoDB-Server)

### Connect to MySQL Server
In the *./config.php* file, let's add `DATASOURCE` directory like as following example.
```php
$config = array(
  ...
  'DATASOURCE' => array(
    'server' => array( 
      'default' => 'myapp', 
      'mysql'   => array (
        'driver' => 'mysql', 
        'username' => 'yourname', 
        'password' => '***', 
        'hostname' => 'localhost', 
        'port'     => '3306', 
      )
    ),
    'myapp' => array (
      'server' => 'mysql', 
      'database' => 'dbname', 
      'prefix' => '...', 
    ),
  ),
  ...
);
```
If your database hasn't a prefix, you would define the database prefix to empty character. For example
```
'myapp' => array(
  ...
  'prefix' => ""
);
```