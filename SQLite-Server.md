> *Zuuda framework is support SQLite Server, This guide show you how to config zuuda works with SQLite Server.*

### Requirements
Before you connect successfully into database SQLite Server, Your system must be meet the following require.

* SQLite3 PHP extension

### Configurations
For connecting into SQLite Server, you have to config some things like as following example
```php
$configs = array(
  ...
  'DATASOURCE' => array(
    'server' => array( 
      'default'	=> 'appdb', 
      'sqlite'	=> array(
        'driver'=> 'sqlite', 
      ), 
    ),
    'appdb' => array(
      'server' => 'sqlite', 
      'database' => '_db/dbfile.db', 
      'prefix' => ''
    ), 
  ),
  ...
);
```