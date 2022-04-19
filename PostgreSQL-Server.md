> *Zuuda framework is support PostgreSQL Server, This guide show you how to config zuuda works with PostgreSQL Server.*

### Requirements
Before connect to PostgreSQL Server, your system must be meet the following requires.

* PostgreSQL PHP extension

### Configurations
For connecting into PostgreSQL Server, your project must be config like as following code in *./config.php* file.
```php
$configs = array(
  ...
  'DATASOURCE' => array(
    'server' => array( 
      'default' => 'pgapp', 
      'pgsql' => array( 
        'driver' => 'pgsql',
        'username' => 'your_username', 
        'password' => 'your_password', 
        'hostname' => 'localhost', 
        'port'     => '5432', 
      ), 
    ),
    'pgapp' => array(
      'server' => 'pgsql', 
      'database' => 'dvdrental', 
      'prefix'	=> 'table_prefix', 
    ), 
  ), 
  ...
);
```
After config for database connection, now your project can connect to PostgreSQL Server.