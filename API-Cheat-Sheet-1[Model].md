> *Handle the data-source.*

**Parameter**
* Has no parameter.

***
### Working with Mysql Server.
Model class used in zuuda like as following example,
```php
use Zuuda\Model;

class UserModel extends Model 
{
  protected $_primaryKey = "id";
  protected $_table = "users";
  protected $_model = "User";
  protected $_alias = "user";
  function __construct()
  {
    parent::__construct();
  }
}
```
### Working with PostgreSQL Server
The model of PostgreSQL Server used like as following example,
```php
use Zuuda\SQLpg\Model;

class UserModel extends Model
{
  protected $_primaryKey = "id";
  protected $_table = "users";
  protected $_alias = "user";
  protected $_model = "User";
  function __construct() 
  {
    parent::__construct();
  }
}
```
### Working with SQLite Server
The model of SQLite Server used like as following example
```php
use Zuuda\SQLite\Model;

class UserModel extends Model
{
  protected $_primaryKey = "id";
  protected $_table = "users";
  protected $_alias = "user";
  protected $_model = "User";
  function __construct() 
  {
    parent::__construct();
  }
}
```
### Working with MongoDB Server
The model of MongoDB Server used like as following example, 
```php
use Zuuda\NoSQL\MongoDB\Model;

class UserModel extends Model
{
  protected $_schema = array(
    '_id' => array(Schema::ObjectId, 32), 
    'name'=> array(Schema::String, 127),
  );
  protected $_collection = "users";
  protected $_model = "User";
  function __construct() 
  {
    parent::__construct();
  }
}
```
### Methods
#### `GetPrefix`
[non-static] Retrieve the prefix of the tables.

**Parameter**
* Has no parameter.

**Return**

Returns the prefix of the tables.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    echo $this->model->getPrefix();
  }
}
```
***
#### `GetPrimaryKey`
[non-static] Retrieve the primary key of the model.

**Parameter**
* Has no parameter.

**Return**

Returns the primary key of the table.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    echo $this->model->getPrimaryKey();
  }
}
```
***
#### `GetModel`
[non-static] Retrieve the model name.

**Parameter**
* Has no parameter.

**Return**

Returns the string present the name of model.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    echo $this->model->getModel();
  }
}
```
***
#### `GetTable`
[non-static] Retrieve the table of the model.

**Parameter**
* Has no parameter.

**Return**

Returns the table name of the model.

**Example**
```php
class ExampleControler extends Controller
{
  function IndexAction()
  {
    echo $this->model->getTable();
  }
}
```
***
#### `GetAlias`
[non-static] Retrieve the alias name of the model.

**Parameter**
* Has no parameter.

**Return**

Returns the alias name of the model.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    echo $this->model->getAlias();
  }
}
```
***
#### `GetUnits`
[non-static] Retrieve the number of units.

**Parameter**
* Has no parameter.

**Return**

Returns the number of units of the table.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    echo $this->model->getUnits();
  }
}
```
***
#### `GetModelName`
[non-static] Retrieve the model name.

**Parameter**
* Has no parameter.

**Return**

Returns the string presents the model name.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    echo $this->model->getModelName();
  }
}
```
***
#### `GetTableName`
[non-static] Retrieve the table name of the model.

**Parameter**
* Has no parameter.

**Return**

Returns the string is present table name.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    echo $this->model->getTableName();
  }
}
```
***
#### `GetAliasName`
[non-static] Retrieve the alias name of the mode.

**Parameter**
* Has no parameter.

**Return**

Returns the string is present the alias name of model.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    echo $this->model->getAliasName();
  }
}
```
***
#### `GetUnitsSize`
[non-static] Retrieve the unit size.

**Parameter**
* Has no parameter.

**Return**

Returns the number is present the number of units.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    echo $this->model->getUnitsSize();
  }
}
```
***
#### `Set`
[non-static] Set the data to model.

**Parameter**
* `...:any` - The data want to assign. Required

**Return**

Returns the model.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    echo $this->model->set('name', "John Paul");
  }
}
```
If you want to set mulitple data, let's use the data array.
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->model->set(array(
      'name'=> "John Paul", 
      'age' => 33
    ));
  }
}
```
***
#### `Assign`
[non-static] Set the data.

**Parameter**
* `...:any` - The data want to assign. Required

**Return**

Returns the model.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->assign('name', "John Paul");
  }
}
```
Assign the multiple data.
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->assign(array(
      'name' => "John Paul", 
      'age'  => 33, 
    ));
  }
}
```
***
#### `Require`
[non-static] Require the model.

**Parameter**
* `$model:string` - The name of model. Required

**Return**

Returns the required model.

**Example**
```php
class UserModel extends Model
{
  function blog() 
  {
    return $this->hasOne('Avatar', 'avatars', 'id', 'avatar_id');
  }
  function __construct()
  {
    parent::__construct();
    $this->require('blog');
  }
}
```
***
#### `SetPrefix`
[non-static] Set the prefix of the model.

**Parameter**
* `$prefix:string` - The prefix want to set to model. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->setPrefix('tbl_');
  }
}
```
***
#### `SetModel`
[non-static] Set the model name.

**Parameter**
* `$model:string` - The model name. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleControler extends Controller
{
  function IndexAction()
  {
    $this->model->setModel('Admin');
  }
}
```
***
#### `SetAlias`
[non-static] Set the alias of the model.

**Parameter**
* `$alias:string` - The alias of the model. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->setAlias('comment_user');
  }
}
```
***
#### `SetTable`
[non-static] Set table of the model.

**Parameter**
* `$table_name:string` - The table name. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->model->setTable('comments');
  }
}
```
***
#### `SetModelName`
[non-static] Set the model name.

**Parameter**
* `$model:string` - The model name. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction() 
  {
    $this->model->setModelName('Comment');
  }
}
```
***
#### `SetAliasName`
[non-static] Set alias name of the model.

**Parameter**
* `$alias:string` - The alias name. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->setAliasName('comment_user');
  }
}
```
***
#### `SetTableName`
[non-static] Set the table of the model.

**Parameter**
* `$table:string` - The table name. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->setTableName('comments');
  }
}
```
***
#### `SetUnitsSize`
[non-static] Set number of units.

**Parameter**
* `$number_units:number` - The number of units. Required

**Return**

Returns the model instance.

**Example**
```php
class ExampleController extends Controller
{
  function IndexAction()
  {
    $this->model->setUnitsSize(3);
  }
}
```
***
#### `Select`
[non-static] Select the field.

**Parameter**
* `...:list` - The fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->select('name');
```
**Example 02**
```php
$this->model->select(['name'=>'named']);
```
**Example 03**
```php
$this->model->select(['name'=>'named'], 'title');
```
**Example 04**
```php
$this->model->select(
  ['name'=>'named'], 
  ['title'=>'description']
);
```
**Example 05**
```php
$this->model->select('name', 'title', 'description');
```
**Example 06**
```php
$this->model->select(['name'=>'named', 'title', 'description']);
```
**Example 07**
```php
$this->model->select(array(
  ['name'=>'named'], 
  'title', 
  'description'
));
```
**Example 08**
```php
$this->model->select('count(id)');
```
**Example 09**
```php
$this->model->select(['count(id)' => 'count']);
```
***
#### `Grab`
[non-static] Select the data field.

**Parameter**
* `...:list` - The data fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->grab('name');
```
**Example 02**
```php
$this->model->grab(['name'=>'named']);
```
**Example 03**
```php
$this->model->grab(['name'=>'named'], 'title');
```
**Example 04**
```php
$this->model->grab(['name'=>'named'], ['title'=>'subject']);
```
**Example 05**
```php
$this->model->grab('name', 'title', 'description');
```
**Example 06**
```php
$this->model->grab(array(
  'name'=>'named', 
  'title', 
  'description'
));
```
**Example 07**
```php
$this->model->grab(array(
  ['name'=>'named'], 
  'title', 
  'description'
));
```
**Example 08**
```php
$this->model->grab('count(id)');
```
**Example 09**
```php
$this->model->grab(['count(id)'=>'count']);
```
***
#### `Bound`
[non-static] Select data fields.

**Parameter**
* `...:list` - The fields want to select. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->bound('name');
```
**Example 02**
```php
$this->model->bound(['name'=>'named']);
```
**Example 03**
```php
$this->model->bound(['name'=>'named'], 'title');
```
**Example 04**
```php
$this->model->bound(
  ['name'=>'named'], 
  ['title'=>'subject']
);
```
**Example 05**
```php
$this->model->bound('name', 'title', 'description');
```
**Example 06**
```php
$this->model->bound(array(
  'name' => 'named', 
  'title', 
  'description'
));
```
**Example 07**
```php
$this->model->bound(array(
  ['name' => 'named'], 
  'title', 
  'description' 
));
```
**Example 08**
```php
$this->model->bound('count(id)');
```
**Example 09**
```php
$this->model->bound(['count(id)'=>'count']);
```
***
#### `Unbound`
[non-static] Ignore data fields.

**Parameter**
* `...:list` - The field want to ignore. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->unbound('name');
```
**Example 02**
```php
$this->model->unbound(['name']);
```
**Example 03**
```php
$this->model->unbound('name', 'title', 'description');
```
**Example 04**
```php
$this->model->unbound(['name', 'title', 'description']);
```
***
#### `Ungrab`
[non-static] Ignore the fields.

**Parameter**
* `...:list` - The fields is ignore. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->ungrab('name');
```
**Example 02**
```php
$this->model->ungrab(['name']);
```
**Example 03**
```php
$this->model->ungrab('name', 'title', 'description');
```
**Example 04**
```php
$this->model->ungrab(array('name', 'title', 'description'));
```
***
#### `Unselect`
[non-static] Ignore data fields.

**Parameter**
* `...:list` - Ignore the data fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->unselect('name');
```
**Example 02**
```php
$this->model->unselect(['name']);
```
**Example 03**
```php
$this->model->unselect('name', 'title', 'description');
```
**Example 04**
```php
$this->model->unselect(['name', 'title', 'description']);
```
***
#### `Secure`
[non-static] Ignore the data fields.

**Parameter**
* `...:list` - The fields want to ignore. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->secure('name');
```
**Example 02**
```php
$this->model->secure(['name']);
```
**Example 03**
```php
$this->model->secure('name', 'title', 'description');
```
**Example 04**
```php
$this->model->secure(['name', 'title', 'description']);
```
***
#### `Unsecure`
[non-static] Abort from ignoring data fields.

**Parameter**
* `...:list` - The field want to abort from ignoring. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->unsecure('name');
```
**Example 02**
```php
$this->model->unsecure(['name']);
```
**Example 03**
```php
$this->model->unsecure('name', 'title', 'description');
```
**Example 04**
```php
$this->model->unsecure(['name', 'title', 'description']);
```
***
#### `Between`
[non-static] Make a between query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->between(
  'request_time', 
  array('2020-02-20 20:20:20', '2020-03-30 30:30:30')
);
```
**Example 02**
```php
$this->model->between(
  array('request_time' => array('2019-05-01 00:00:00', '2019-06-01 00:00:10')), 
  array('changed_time' => array('2019-05-01 00:00:00', '2019-06-01 00:00:10')), 
  array('created_time' => array('2019-05-01 00:00:00', '2019-06-01 00:00:10')), 
);
```
***
#### `Where`
[non-static] Make the where query.

**Parameter**
* `...:list` - The field for query. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->where('id', '===', 1234);
```
**Example 02**
```php
$this->model->where('id', '==', 1234);
```
**Example 03**
```php
$this->model->where('id', '=', 1234);
```
**Example 04**
```php
$this->model->where('id', 1234);
```
**Example 05**
```php
$this->model->where(1234);
```
**Example 06**
```php
$this->model->where('id', '>', 1234);
```
**Example 07**
```php
$this->model->where('id', '>=', 1234);
```
**Example 08**
```php
$this->model->where('id', '<', 1234);
```
**Example 09**
```php
$this->model->where('id', '<=', 1234);
```
**Example 10**
```php
$this->model->where('id', '!=', 1234);
```
**Example 11**
```php
$this->model->where('id', 'between', 1230, 1234);
```
**Example 12**
```php
$this->model->where('id', 'equal', 1234);
```
**Example 13**
```php
$this->model->where('id', 'greater than', 1234);
```
**Example 14**
```php
$this->model->where('id', 'greater than or equal', 1234);
```
**Example 15**
```php
$this->model->where('id', 'is', 1234);
```
**Example 16**
```php
$this->model->where('id', 'in', 1230, 1231, 1232, 1234, 1235);
```
**Example 17**
```php
$this->model->where('name', 'in', ['apple', 'banana', 'coconut']);
```
**Example 18**
```php
$this->model->where('id', 'is not', 1234);
```
**Example 19**
```php
$this->model->where('id', 'is not null');
```
**Example 20**
```php
$this->model->where('id', 'less than', 1234);
```
**Example 21**
```php
$this->model->where('id', 'less than or equal', 1234);
```
**Example 22**
```php
$this->model->where('tag', 'like', '%ppl%');
```
**Example 23**
```php
$this->model->where('id', 'not', 1234);
```
**Example 24**
```php
$this->model->where('id', 'not null');
```
**Example 25**
```php
$this->model->where('id', 'not equal', 1234);
```
**Example 26**
```php
$this->model->where('id', 'not in', 1230, 1231, 1232, 1233);
```
**Example 27**
```php
$this->model->where('id', 'not in', [1230, 1231, 1232, 1233]);
```
**Example 28**
```php
$this->model->where('id', 'not like', '%ppl%');
```
**Example 29**
```php
$this->model->where(array(
  array('id', 'between', array(1230, 1234)),
  array('title', 'like', '%ppl%')
));
```
[Read More](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-2%5BModel%5D)