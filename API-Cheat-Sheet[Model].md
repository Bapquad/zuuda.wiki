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
***
#### `Equal`
[non-static] Make a equality query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->equal('id', 1234);
```
**Example 02**
```php
$this->model->equal(array(
  'id' => 1234, 
  'name' => "apple"
));
```
**Example 03**
```php
$this->model->equal(
  array('id', 1234), 
  array('name' => "apple")
);
```
**Example 04**
```php
$this->model->where(array(
  array('id', 1234), 
  array('name' => "apple")
));
```
***
#### `__()`
[non-static] Make the equality query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->__(1234);
```
**Example 02**
```php
$this->model->__('id', 1234);
```
**Example 03**
```php
$this->model->__(array(
  'id' => 1234, 
  'name' => "apple"
));
```
**Example 04**
```php
$this->model->__(
  array('id', 1234), 
  array('name' => "apple")
);
```
**Example 05**
```php
$this->model->__(array(
  array('id', 1234), 
  array('name', "Apple")
));
```
***
#### `Eq`
[non-static] Making the equality query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01: Using default primary key.**
```php
$this->model->eq(1234);
```
**Example 02**
```php
$this->model->eq('id', 1234);
```
**Example 03**
```php
$this->model->eq(array(
  'id' => 1234, 
  'name' => "apple"
));
```
**Example 04**
```php
$this->model->eq(
  array('id', 1234), 
  array('name' => "apple")
);
```
**Example 05**
```php
$this->model->eq(array(
  array('id', 1234), 
  array('name' => "apple")
));
```
***
#### `Greater`
[non-static] Makes the greater than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greater('id', 1234);
```
**Example 02**
```php
$this->model->greater(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->greater(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->greater(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Gt`
[non-static] Makes the greater than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->gt('id', 1234);
```
**Example 02**
```php
$this->model->gt(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$this->model->gt(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$this->model->gt(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThan`
[non-static] Makes the greater than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThan('id', 1234);
```
**Example 02**
```php
$this->model->greaterThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->greaterThan(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->greaterThan(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThanOrEqual`
[non-static] Make the greater than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThanOrEqual('id', 1234);
```
**Example 02**
```php
$this->model->greaterThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->greaterThanOrEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->greaterThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Gteq`
[non-static] Makes the greater than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->gteq('id', 1234);
```
**Example 02**
```php
$this->model->gteq(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$this->model->gteq(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$this->model->gteq(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `In`
[non-static] Makes the `IN` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->in('id', array(1230, 1231, 1232, 1233, 1234));
```
**Example 02**
```php
$this->model->in('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->in(
  'id'   => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214, 3215)
);
```
***
#### `Is`
[non-static] Makes the `IS` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->is('id', 1234);
```
**Example 02**
```php
$this->model->is(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->is(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->is(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNot`
[non-static] Makes the `ISNOT` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNot('id', 1234);
```
**Example 02**
```php
$this->model->isNot(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->isNot(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->isNot(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNotNull`
[non-static] Makes the `ISNOT NULL` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNotNull('id');
```
**Example 02**
```php
$this->model->isNotNull('id', 'name');
```
**Example 03**
```php
$this->model->isNotNull(array('id', 'name'));
```
***
#### `IsNull`
[non-static] Makes the `IS NULL` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNull('id');
```
**Example 02**
```php
$this->model->isNull('id', 'name');
```
**Example 03**
```php
$this->model->isNull(array('id', 'name'));
```
***
#### `Less`
[non-static] Makes the less than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instasnce.

**Example 01**
```php
$this->model->less('id', 1234);
```
**Example 02**
```php
$this->model->less(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->less(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->less(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThan`
[non-static] Makes the less than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model  instance.

**Example 01**
```php
$this->model->lessThan('id', 1234);
```
**Example 02**
```php
$this->model->lessThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->lessThan(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->lessThan(array(
  array('id', 1234), 
  array('item' => 123456789)
));
```
***
#### `Lt`
[non-static] Makes the less than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lt('id', 1234);
```
**Example 02**
```php
$this->model->lt(
  array('id', 1234), 
  array('item' => 123456789)
);
```
**Example 03**
```php
$this->model->lt(array(
  'id'   => 1234, 
  'item' => 123456789
));
```
**Example 04**
```php
$this->model->lt(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThanOrEqual`
[non-static] Makes the less than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessThanOrEqual('id', 1234);
```
**Example 02**
```php
$this->model->lessThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->lessThanOrEqual(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->lessThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Lteq`
[non-static] Makes the less than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lteq('id', 1234);
```
**Example 02**
```php
$this->model->lteq(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->lteq(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example0 04**
```php
$this->model->lteq(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Like`
[non-static] Makes the `LIKE` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->like('name', "%ppl%");
```
**Example 02**
```php
$this->model->like(
  array('name', "%ppl%"), 
  array('title' => "%ple")
);
```
**Example 03**
```php
$this->model->like(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 04**
```php
$this->model->like(array(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
));
```
***
#### `Not`
[non-static] Makes the `NOT` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->not('id', 1234);
```
**Example 02**
```php
$this->model->not(
  'id' => 1234, 
  'time' => 123456789
);
```
**Example 03**
```php
$this->model->not(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->not(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotBetween`
[non-static] Makes the `NOT BETWEEN` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notBetween(
  'request_time', 
  array('2019-05-01 00:00:00', '2019-06-01 00:00:00')
);
```
**Example 02**
```php
$this->model->notBetween(array(
  array('request_time', array('2019-05-01 00:00:00', '2019-06-01 00:00:00')), 
  array('changed_time', array('2019-05-01 00:00:00', '2019-06-01 00:00:00')),
  array('created_time', array('2019-05-01 00:00:00', '2019-06-01 00:00:00'))
));
```
***
#### `Diff`
[non-static] Makes the not equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->diff('id', 1234);
```
**Example 02**
```php
$this->model->diff(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->diff(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->diff(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotEqual`
[non-static] Make the not equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notEqual('id', 1234);
```
**Example 02**
```php
$this->model->notEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->notEqual(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->notEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotIn`
[non-static] Makes the `NOT IN` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notIn('id', array(1230, 1231, 1232, 1233));
```
**Example 02**
```php
$this->model->notIn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->notIn(array(
  array('id'   => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
));
```
***
#### `NotLike`
[non-static] Makes the `NOT LIKE` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notLike('id', 1234);
```
**Example 02**
```php
$this->model->notLike(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->notLike(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->notLike(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Ne`
[non-static] Makes the not equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->ne('id', 1234);
```
**Example 02**
```php
$this->model->ne(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->ne(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->ne(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotNull`
[non-static] Makes the `NOT NULL` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notNull('id');
```
**Example 02**
```php
$this->model->notNull('id', 'name');
```
**Example 03**
```php
$this->model->notNull(array('id', 'time'));
```
***
#### `WhereOr`
[non-static] Makes the `WHERE OR` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->whereOr(array(
  'id' => 1234, 
  'name' => "John Paul", 
  'user' => 3214
));
```
**Example 02**
```php
$this->model->whereOr(array(
  array('id' => 1234), 
  array('name' => "John Paul"), 
  array('user' => 3214)
));
```
**Example 03**
```php
$this->model->whereOr(array(
  array('id', 1234), 
  array('name', "John Paul"), 
  array('user', 3214)
));
```
**Example 04**
```php
$this->model->whereOr(array(
  array('id', '==', 1234), 
  array('name', '==', "John Paul"), 
  array('time', '!=', 123456789)
));
```
**Example 05**
```php
$this->model->whereOr(
  array('id', '==', 1234), 
  array('name', '==', "John Paul"), 
  array('time', '!=', 123456789)
);
```
***
#### `BetweenOr`
[non-static] Makes the `BETWEEN OR` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->betweenOr(array(
  array('id'   => array(1230, 1234)), 
  array('user' => array(3210, 3214)),
));
```
**Example 02**
```php
$this->model->betweenOr(
  array('id'   => array(1230, 1234)), 
  array('user' => array(3210, 3214))
);
```
***
#### `EqualOr`
[non-static] Makes the equal or query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->equalOr(array(
  'id'   => 1234, 
  'name' => "John Paul"
));
```
**Example 02**
```php
$this->model->equalOr(
  array('id'   => 1234), 
  array('name' => "John Paul")
);
```
***
#### `GreaterOr`
[non-static] Makes the greater or query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greateror(
  array('id', 1234), 
  array('time', 123456789),
);
```
**Example 02**
```php
$this->model->greateror(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
***
#### `GreaterThanOr`
[non-static] Makes the query with greater than or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThanOr(
  array('id'   => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->greaterThanOr(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
***
#### `GreaterThanOrEqualOr`
[non-static] Makes the query with greater than or equal or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThanOrEqualOr(
  array('id'   => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->greaterThanOrEqualOr(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
***
#### `InOr`
[non-static] Makes the query with in or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->inOr(
  array('id' => array(1230, 1231, 1232, 1233)), 
  array('user' => array(3210, 3212, 3213))
);
```
**Example 02**
```php
$this->model->inOr(array(
  'id' => array(1230, 1232, 1233, 1234), 
  'user' => array(3210, 3212, 3213)
));
```
***
#### `IsOr`
[non-static] Makes the query with is or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isOr(
  array('id' => 1234), 
  array('name' => "John Paul")
);
```
**Example 02**
```php
$this->model->isOr(array(
  'id'   => 1234, 
  'name' => "John Paul"
));
```
***
#### `IsNotOr`
[non-static] Makes the query with is not or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNotOr(
  array('id' => 1234), 
  array('name' => "John Paul")
);
```
**Example 02**
```php
$this->model->isNotOr(array(
  'id' => 1234, 
  'name' => "John Paul"
));
```
***
#### `IsNotNullOr`
[non-static] Makes the query with is not null or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNotNullOr('id', 'name', 'description');
```
**Example 02**
```php
$this->model->isNotNullOr(array('id', 'name'));
```
***
#### `IsNullOr`
[non-static] The query with is null or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNullOr('id', 'name', 'description');
```
**Example 02**
```php
$this->model->isNullOr(array('name', 'description'));
```
***
#### `LessOr`
[non-static] Makes the query with less or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->lessOr(array(
  'id' => 1234, 
  'item' => 123456789
));
```
***
#### `LessThanOr`
[non-static] Makes the query with less than or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessThanOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->lessThanOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `LessThanOrEqualOr`
[non-static] Makes the query with less than or equal or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessThanOrEqualOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->lessThanOrEqualOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `LikeOr`
[non-static] Makes the query with like or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->likeOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->likeOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `NotOr`
[non-static] Makes the query with not or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->notOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `NotBetweenOr`
[non-static] Makes the query with not between or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notBetweenOr(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
);
```
**Example 02**
```php
$this->model->notBetweenOr(array(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
));
```
***
#### `NotEqualOr`
[non-static] Makes the query with not equal or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notEqualOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->notEqualOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `NotInOr`
[non-static] Makes the query with not in or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notInOr(
  array('id' => array(1230, 1231, 1232)), 
  array('user' => array(3210, 3211, 3212))
);
```
**Example 02**
```php
$this->model->notInOr(array(
  'id' => array(1230, 1231, 1232), 
  'user' => array(3210, 3211, 3212)
));
```
***
#### `NotLikeOr`
[non-static] Makes the query with not like or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notLikeOr(
  array('name' => "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 02**
```php
$this->model->notLikeOr(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
***
#### `NotNullOr`
[non-static] Makes the query with not null or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notNullOr('id', 'name');
```
**Example 02**
```php
$this->model->notNullOr(array('id', 'name'));
```
***
#### `BetweenOn`
[non-static] Makes the query with between on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->betweenOn('id', array(1230, 1234));
```
**Example 02**
```php
$model->betweenOn(array(
  array('id' => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
));
```
***
#### `WhereOn`
[non-static] Makes the query with where on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->whereOn('id', 1234);
```
**Example 02**
```php
$model->whereOn('id', '=', 1234);
```
**Example 03**
```php
$model->whereOn('id', '==', 1234);
```
**Example 04**
```php
$model->whereOn('id', '===', 1234);
```
**Example 05**
```php
$model->whereOn('id', '!=', 1234);
```
**Example 06**
```php
$model->whereOn('id', '>', 1234);
```
**Example 07**
```php
$model->whereOn('id', '>=', 1234);
```
**Example 08**
```php
$model->whereOn('id', '<', 1234);
```
**Example 09**
```php
$model->whereOn('id', '<=', 1234);
```
**Example 10**
```php
$model->whereOn('id', 'between', 1230, 1234);
```
**Example 11**
```php
$model->whereOn('id', 'equal', 1234);
```
**Example 12**
```php
$model->whereOn('id', 'greater than', 1234);
```
**Example 13**
```php
$model->whereOn('id', 'greater than or equal', 1234);
```
**Example 14**
```php
$model->whereOn('id', 'is', 1234);
```
**Example 15**
```php
$model->whereOn('id', 'in', 1230, 1231, 1232, 1233, 1234);
```
**Example 16**
```php
$model->whereOn('name', 'in', array("apple", "banana", "coconut"));
```
**Example 17**
```php
$model->whereOn('id', 'is not', 1234);
```
**Example 18**
```php
$model->whereOn('id', 'is not', NULL);
```
**Example 19**
```php
$model->whereOn('id', 'less than', 1234);
```
**Example 20**
```php
$model->whereOn('id', 'less than or equal', 1234);
```
**Example 21**
```php
$model->whereOn('name', 'like', "%ppl%");
```
**Example 22**
```php
$model->whereOn('id', 'not', 1234);
```
**Example 23**
```php
$model->whereOn('id', 'not', NULL);
```
**Example 24**
```php
$model->whereOn('id', 'not equal', 1234);
```
**Example 25**
```php
$model->whereOn('id', 'not in', 1230, 1231, 1232, 1233);
```
**Example 26**
```php
$model->whereOn('name', 'not in', array("apple", "banana", "coconut"));
```
**Example 27**
```php
$model->whereOn('id', 'not like', "%ppl%");
```
**Example 28**
```php
$model->whereOn('id', '`Category`.`user_id`');
```
**Example 29**
```php
$model->whereOn(array(
  array('id', '==', '`Category`.`user_id`'), 
  array('id', 'between', array(1230, 1234))
));
```
**Example 30**
```php
$model->whereOn(array(
  array('id', '=', '`Category`.`user_id`'), 
  array('id', 'between', 1230, 1234)
));
```
***
#### `EqualOn`
[non-static] Makes the query with equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->equalOn('id', 1234);
```
**Example 02**
```php
$model->equalOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$model->equalOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$model->equalOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterOn`
[non-static] Makes the query with greater on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->greaterOn('id', 1234);
```
**Example 02**
```php
$model->greaterOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$model->greaterOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$model->greaterOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThanOn`
[non-static] Makes the query with greater than on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->greaterThanOn('id', 1234);
```
**Example 02**
```php
$model->greaterThanOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$model->greaterThanOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$model->greaterThanOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThanOrEqualOn`
[non-static] Makes the query with greater than or equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->greaterThanOrEqualOn('id', 1234);
```
**Example 02**
```php
$model->greaterThanOrEqualOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->greaterThanOrEqualOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->greaterThanOrEqualOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `InOn`
[non-static] Makes the query with `IN` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->inon('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 02**
```php
$model->inon('id', array(1230, 1231, 1232, 1233));
```
**Example 03**
```php
$model->inon(array(
  array('id' => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(1230, 1231, 1232, 1233))
));
```
***
#### `IsOn`
[non-static] Makes the query with `IS` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->ison('id', 1234);
```
**Example 02**
```php
$model->ison(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->ison(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->ison(array(
  array('id' => 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNotOn`
[non-static] Makes the query with `IS NOT` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->isNotOn('id', 1234);
```
**Example 02**
```php
$model->isNotOn(
  'id' => 1234, 
  'time' => 123456789
);
```
**Example 03**
```php
$model->isNotOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->isNotOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNotNullOn`
[non-static] Makes the query with is not null on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->isNotNullOn('id');
```
**Example 02**
```php
$model->isNotNullOn('id', 'name');
```
**Example 03**
```php
$model->isNotNullOn(array('id', 'name'));
```
***
#### `IsNullOn`
[non-static] Makes the query with IS NULL on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$mode->isNullOn('id');
```
**Example 02**
```php
$model->isNullOn('id', 'name');
```
**Example 03**
```php
$model->isNullOn(array('id', 'name'));
```
***
#### `LessOn`
[non-static] Makes the query with less on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->lessOn('id', 1234);
```
**Example 02**
```php
$model->lessOn(
  array('id', 1234), 
  array('time', 123456789)
);
```
**Example 03**
```php
$model->lessOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->lessOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThanOn`
[non-static] Makes the query with less than on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->lessThanOn('id', 1234);
```
**Example 02**
```php
$model->lessThanOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->lessThanOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->lessThanOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThanOrEqualOn`
[non-static] Makes the query with less than or equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->lessThanOrEqualOn('id', 1234);
```
**Example 02**
```php
$model->lessThanOrEqualOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->lessThanOrEqualOn(array(
  'id' => 1234, 
  'item' => 123456789
));
```
**Example 04**
```php
$model->lessThanOrEqualOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LikeOn`
[non-static] Makes the query with `LIKE` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->likeOn('name', "%ppl%");
```
**Example 02**
```php
$model->likeOn(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 03**
```php
$model->likeOn(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 04**
```php
$model->likeOn(array(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
));
```
***
#### `NotOn`
[non-static] Makes the query with `NOT` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notOn('id', 1234);
```
**Example 02**
```php
$model->notOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->notOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->notOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotBetweenOn`
[non-static] Makes the query with `NOT BETWEEN` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notBetweenOn('id', array(1230, 1234));
```
**Example 02**
```php
$model->notBetweenOn(array(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
));
```
***
#### `NotEqualOn`
[non-static] Makes the query with not equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notEqualOn('id', 1234);
```
**Example 02**
```php
$model->notEqualOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->notEqualOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->notEqualOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotInOn`
[non-static] Makes the query with `NOT IN` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notInOn('id', array(1230, 1231, 1232, 1233, 1234));
```
**Example 02**
```php
$model->notInOn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$model->notInOn(array(
  array('id' => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
));
```
***
#### `NotLikeOn`
[non-static] Makes the query with `NOT LIKE` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notLikeOn('id', 1234);
```
**Example 02**
```php
$model->notLikeOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->notLikeOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->notLikeOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotNullOn`
[non-static] Makes the query with `NOT NULL` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notNullOn('id');
```
**Example 02**
```php
$model->notNullOn('id', 'name');
```
**Example 03**
```php
$model->notNullOn(array('id', 'name'));
```
***
#### `OrBetween`
[non-static] Makes the query with `OR BETWEEN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orBetween('id', array(1230, 1234));
```
**Example 02**
```php
$this->model->orBetween(array(
  array('id' => array(1230, 1234))
  array('user' => array(3210, 3214))
));
```
***
#### `OrWhere`
[non-static] Makes the query with `OR` where.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orWhere('id', '===', 1234);
```
**Example 02**
```php
$this->model->orWhere('id', '==', 1234);
```
**Example 03**
```php
$this->model->orWhere('id', '=', 1234);
```
**Example 04**
```php
$this->model->orWhere('id', 1234);
```
**Example 05**
```php
$this->orWhere('id', '!=', 1234);
```
**Example 06**
```php
$this->model->orWhere('id', '>', 1234);
```
**Example 07**
```php
$this->model->orWhere('id', '>=', 1234);
```
**Example 08**
```php
$this->model->orWhere('id', '<', 1234);
```
**Example 09**
```php
$this->model->orWhere('id', '<=', 1234);
```
**Example 10**
```php
$this->model->orWhere('id', 'between', 1230, 1234);
```
**Example 11**
```php
$this->model->orWhere('id', 'equal', 1234);
```
**Example 12**
```php
$this->model->orWhere('id', 'greater than', 1234);
```
**Example 13**
```php
$this->model->orWhere('id', 'greater than or equal', 1234);
```
**Example 14**
```php
$this->model->orWhere('id', 'is', 1234);
```
**Example 15**
```php
$this->model->orWhere('id', 'in', 1230, 1231, 1232, 1233, 1234);
```
**Example 16**
```php
$this->model->orWhere('name', 'in', array("apple", "banana", "coconut"));
```
**Example 17**
```php
$this->model->orWhere('id', 'is not', 1234);
```
**Example 18**
```php
$this->model->orWhere('id', 'is not', NULL);
```
**Example 19**
```php
$this->model->orWhere('id', 'less than', 1234);
```
**Example 20**
```php
$this->model->orWhere('id', 'less than or equal', 1234);
```
**Example 21**
```php
$this->model->orWhere('name', 'like', "%ppl%");
```
**Example 22**
```php
$this->model->orWhere('id', 'not', 1234);
```
**Example 23**
```php
$this->model->orWhere('id', 'not', NULL);
```
**Example 24**
```php
$this->model->orWhere('id', 'not equal', 1234);
```
**Example 25**
```php
$this->model->orWhere('id', 'not in', 1230, 1231, 1232, 1233);
```
**Example 26**
```php
$this->model->orWhere('name', 'not in', array("apple", "banana", "coconut"));
```
**Example 27**
```php
$this->model->orWhere('id', 'not like', "%ppl%");
```
**Example 28**
```php
$this->model->orWhere(array(
  array('id', 'between', array(1230, 1234)), 
  array('title', 'like', "%ppl%")
));
```
***
#### `OrEqual`
[non-static] Makes the query with `OR` equal.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orEqual('id', 1234);
```
**Example 02**
```php
$this->model->orEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrGreater`
[non-static] Makes the query with `OR` greater.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreater('id', 1234);
```
**Example 02**
```php
$this->model->orGreater(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreater(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreater(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrGreaterThan`
[non-static] Makes the query with `OR` greater than.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThan('id', 1234);
```
**Example 02**
```php
$this->model->orGreaterThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreaterThan(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreaterThan(array(
  array('id', 1234), 
  array('item' => 123456789)
));
```
***
#### `OrGreaterThanOrEqual`
[non-static] Makes the query with `OR` greater than or equal.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThanOrEqual('id', 1234);
```
**Example 02**
```php
$this->model->orGreaterThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreaterThanOrEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreaterThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrIn`
[non-static] Makes the query with `OR IN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIn('id', array(1230, 1231, 1232, 1233));
```
**Example 02**
```php
$this->model->orIn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->orIn(array(
  array('id'   => array(1230, 1231, 1232, 1233)), 
  array('name' => array("apple", "banana", "coconut"))
));
```
***
#### `OrIs`
[non-static] Makes the query with `OR IS`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->oris('is', 1234);
```
**Example 02**
```php
$this->model->oris(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->oris(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->oris(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrIsNot`
[non-static] Makes the query with `OR IS NOT`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNot('id', 1234);
```
**Example 02**
```php
$this->model->orIsNot(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orIsNot(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orIsNot(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrIsNotNull`
[non-static] Makes the query with `OR IS NOT NULL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNotNull('id');
```
**Example 02**
```php
$this->model->orIsNotNull('id', 'name');
```
**Example 03**
```php
$this->model->orIsNotNull(array('id', 'name'));
```
***
#### `OrIsNull`
[non-static] Makes the query with `OR IS NULL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNull('id');
```
**Example 02**
```php
$this->model->orIsNull('id', 'title');
```
**Example 03**
```php
$this->model->orIsNull(array('id', 'title'));
```
***
#### `OrLess`
[non-static] Makes the query with `OR` less than.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orless('id', 1234);
```
**Example 02**
```php
$this->model->orless(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orless(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orless(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrLessThan`
[non-static] Makes the query with `OR` less than.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThan('id', 1234);
```
**Example 02**
```php
$this->model->orLessThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orLessThan(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orLessThan(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrLessThanOrEqual`
[non-static] Makes the query with `OR` less than or equal.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThanOrEqual('id', 1234)
```
**Example 02**
```php
$this->model->orLessThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orLessThanOrEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orLessThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrLike`
[non-static] Makes the query with the `OR LIKE`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLike('name', "%ppl%");
```
**Example 02**
```php
$this->model->orLike(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 03**
```php
$this->model->orLike(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 04**
```php
$this->model->orLike(array(
  array('name' => "%ppl%"), 
  array('title', "%ple%")
));
```
***
#### `OrNot`
[non-static] Makes the query with `OR NOT`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instanece.

**Example 01**
```php
$this->model->orNot('id', 1234);
```
**Example 02**
```php
$this->model->orNot(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orNot(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orNot(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrNotBetween`
[non-static] Makes the query with `OR NOT BETWEEN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotBetween('id', array(1230, 1234));
```
**Example 02**
```php
$this->model->orNotBetween(array(
  array('id'   => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
));
```
***
#### `OrNotEqual`
[non-static] Makes the query with `OR NOT EQUAL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotEqual('id', 1234);
```
**Example 02**
```php
$this->model->orNotEqual(
  array('id', 1234), 
  array('time' => 123456)
);
```
**Example 03**
```php
$this->model->orNotEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orNotEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrNotIn`
[non-static] Makes the query with `OR NOT IN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotIn('id', array(1230, 1231, 1232, 1233));
```
**Example 02**
```php
$this->model->orNotIn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->isNotIn(array(
  array('id'   => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
));
```
***
#### `OrNotLike`
[non-static] Makes the query with `OR NOT LIKE`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotLike('name', "%ppl%");
```
**Example 02**
```php
$this->model->orNotLike(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 03**
```php
$this->model->orNotLike(array(
  'name' => "%ppl%", 
  'title' => "%ple%", 
));
```
**Example 04**
```php
$this->model->orNotLike(array(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
));
```
***
#### `OrNotNull`
[non-static] Makes the query with `OR NOT NULL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotNull('id');
```
**Example 02**
```php
$this->model->orNotNull('id', 'name');
```
**Example 03**
```php
$this->model->orNotNull(array('id', 'name'));
```
***
#### `OrWhereAnd`
[non-static] Makes the query with `OR WHERE AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orWhereAnd(array(
  'id'        => 1234, 
  'time'      => 123456789, 
  'published' => 1
));
```
**Example 02**
```php
$this->model->orWhereAnd(array(
  array('id', 1234), 
  array('time' => 123456789), 
  array('user', 3214)
));
```
**Example 03**
```php
$this->model->orWhereAnd(array(
  array('id', '=', 1234), 
  array('user', '=', 3214), 
  array('name', 'like', "%ppl%")
));
```
**Example 04**
```php
$this->model->orWhereAnd(
  array('id', '=', 1234), 
  array('user', '=', 3214), 
  array('time', '>', 123456789)
);
```
***
#### `OrBetweenAnd`
[non-static] Makes the query with `OR BETWEEN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orBetweenAnd(array(
  array('id'   => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
));
```
**Example 02**
```php
$this->model->orBetweenAnd(
  array('id'   => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
);
```
***
#### `OrEqualAnd`
[non-static] Makes the query with `OR` equal `AND`.

**Parameter**
* `...:list` - [non-static] Makes the query with OR equal AND.

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrGreaterAnd`
[non-static] Makes the query with `OR` greater `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orGreaterAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrGreaterThanAnd`
[non-static] Makes the query with `OR` greater than `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThanAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orGreaterThanAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrGreaterThanOrEqualAnd`
[non-static] Makes the query with or greater than or equal and.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThanOrEqualAnd('id', 1234);
```
**Example 02**
```php
$this->model->orGreaterThanOrEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreaterThanOrEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreaterThanOrEqualAnd(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrInAnd`
[non-static] Makes the query with `OR IN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orInAnd(array(
  'id' => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214)
));
```
**Example 02**
```php
$this->model->orInAnd(
  array('id' => array(1230, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213))
);
```
***
#### `OrIsAnd`
[non-static] Makes the query with `OR IS AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orInAnd(array(
  'id' => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214)
));
```
**Example 02**
```php
$this->model->orInAnd(
  array('id' => array(1230, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213))
);
```
***
#### `OrIsNotAnd`
[non-static] Makes the query with `OR IS NOT AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNotAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orIsNotAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrIsNotNullAnd`
[non-static] Makes the query with `OR IS NOT NULL AND`.

**Parameter**
* `...:list` - The list of fields, Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNotNullAnd('id', 'name');
```
**Example 02**
```php
$this->model->orIsNotNullAnd(array('id', 'name'));
```
***
#### `OrIsNullAnd`
[non-static] Makes the query with `OR IS NULL AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNullAnd('id', 'name');
```
**Example 02**
```php
$this->model->orIsNullAnd(array('id', 'name'));
```
***
#### `OrLessAnd`
[non-static] Makes the query with `OR LESS AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orLessAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrLessThanAnd`
[non-static] Makes the query with `OR LESS THAN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThanAnd(
  array('id' => 1234), 
  array('time' => 123456789) 
);
```
**Example 02**
```php
$this->model->orLessThanAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrLessThanOrEqualAnd`
[non-static] Makes the query with `OR LESS THAN OR` equal `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThanOrEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orLessThanOrEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrLikeAnd`
[non-static] Makes the query with `OR LIKE AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLikeAnd(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 02**
```php
$this->model->orLikeAnd(
  array('name' => "%ppl%"), 
  array('title' => "%ple%")
);
```
***
#### `OrNotAnd`
[non-static] Makes the query with `OR NOT AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orNotAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrNotBetweenAnd`
[non-static] Makes the query with `OR NOT BETWEEN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotBetweenAnd(array(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
));
```
**Example 02**
```php
$this->model->orNotBetweenAnd(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
);
```
***
#### `OrNotEqualAnd`
[non-static] Makes the query with `OR NOT` equal `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orNotEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrNotInAnd`
[non-static] Makes the query with `OR NOT IN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotInAnd(
  array('id' => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
);
```
**Example 02**
```php
$this->model->orNotInAnd(array(
  'id'   => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214)
));
```
***
#### `OrNotLikeAnd`
[non-static] Makes the query with `OR NOT LIKE AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotLikeAnd(array(
  'name' => "%ppl%", 
  'title' => "%ple%" 
));
```
**Example 02**
```php
$this->model->orNotLikeAnd(
  array('name' => "%ppl%"), 
  array('title' => "%ple%")
);
```
***
#### `OrNotNullAnd`
[non-static] Makes the query with `OR NOT NULL AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotNullAnd('id', 'name');
```
**Example 02**
```php
$this->model->orNotNullAnd(array('id', 'name'));
```
***
#### `GroupBy`
[non-static] Makes the query with `GROUP BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->groupBy('cate_id');
```
**Example 02**
```php
$this->model->groupBy('count(cate_id)');
```
**Example 03**
```php
$this->model->groupBy('cate_id', 'name');
```
**Example 04**
```php
$this->model->groupBy('count(cate_id)', 'count(name)');
```
**Example 05**
```php
$this->model->groupBy(array('cate_id', 'name'));
```
**Example 06**
```php
$this->model->groupBy(array(
  'count(cate_id)', 
  'count(name)'
));
```
**Example 07**
```php
$this->model->groupBy(
  array('cate_id'), 
  array('name')
);
```
**Example 08**
```php
$this->model->groupBy(
  array('count(cate_id)'), 
  array('count(name)')
);
```
***
#### `Order`
[non-static] Makes the query with `ORDER`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->order('name');
```
**Example 02: Reverse the order.**
```php
$this->model->order('name', 'desc');
```
**Example 03**
```php
$this->model->order(
  array('id', 'desc'), 
  array('name', 'asc')
);
```
**Example 04**
```php
$this->model->order('count(name)', 'desc');
```
**Example 05**
```php
$this->model->order(
  array('count(id)', 'desc'), 
  array('count(name)', 'asc')
);
```
***
#### `OrderBy`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orderBy('name');
```
**Example 02: Reverse the sorting**
```php
$this->model->orderBy('name', 'desc');
```
**Example 03**
```php
$this->model->orderBy(
  array('id', 'desc'), 
  array('name', 'asc')
);
```
**Example 04**
```php
$this->model->orderBy('count(name)', 'desc');
```
**Example 05**
```php
$this->model->orderBy(
  array('count(id)', 'desc'), 
  array('count(name)', 'asc')
);
```
***
#### `Sort`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->sort('name');
```
**Example 02: Reverse the sorting**
```php
$this->model->sort('name', 'desc');
```
**Example 03**
```php
$this->model->sort(
  array('id', 'desc'), 
  array('name', 'asc') 
);
```
**Example 04**
```php
$this->model->sort('count(name)', 'desc');
```
**Example 05**
```php
$this->model->sort(
  array('count(name)', 'asc'), 
  array('count(id)', 'desc')
);
```
***
#### `SortBy`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->sortBy('name'); 
```
**Example 02: Reverse the sorting**
```php
$this->model->sortBy('name', 'desc');
```
**Example 03**
```php
$this->model->sortBy(
  array('name', 'asc'), 
  array('id', 'desc')
);
```
**Example 04**
```php
$this->model->sortBy('count(name)', 'desc');
```
**Example 05**
```php
$this->model->sortBy(
  array('count(name)', 'asc'), 
  array('count(id)', 'desc')
);
```
***
#### `OrderDesc`
[non-static] Makes the query with `ORDER BY DESC`.

**Parameter**
* `$field:string` - The fields want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->orderDesc('id');
```
***
#### `OrderAsc`
[non-static] Makes the query with `ORDER BY ASC`.

**Parameter**
* `$field:string` - The field want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->orderAsc('id');
```
***
#### `SortAsc`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `$field:string` - The field want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->sortAsc('id');
```
***
#### `SortDesc`
[non-static] Makes the query with `ORDER BY DESC`.

**Parameter**
* `$field:string` - The field want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->sortDesc('id');
```
***
#### `Limit`
[non-static] Makes the query with `LIMIT`.

**Parameter**
* `$limit:number` - The limit of number of selected records. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->limit(1000);
```
***
#### `Offset`
[non-static] Makes the query with `OFFSET`.

**Parameter**
* `$skip:number` - The number of skipped steps. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->offset(100);
```
***
#### `Seek`
[non-static] Makes the query with `OFFSET`.

**Parameter**
* `$skip:number` - The number of skipped steps. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->seek(100);
```
***
#### `SetPage`
[non-static] Set the current page for the query.

**Parameter**
* `$page:name` - The number of page want to query. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->setPage(11);
```
***
#### `Page`
[non-static] Set the current page for the query.

**Parameter**
* `$page:number` - The current page. Required

**Return**

Returns the model  instance.

**Example**
```php
$this->model->page(11);
```
***
#### `View`
[non-static] Query the VIEW.

**Parameter**
* `$view_name:string` - The name of the view. Required

**Return**

Returns the result array of VIEW query.

**Example**
```php
$users = $this->model->view('user_list');
```
***
#### `Call`
[non-static] Call the proceduce name.

**Parameter**
* `$proc_name:string` - The name of proceduce. Required
* `...:list` - The in or out variable name. Optional

**Return**

Returns the result of proceduce calling.

**Example 01**
```php
$this->model->call('proc_name', 'in', '&out');
```
**Example 02**
```php
$this->model->call('proc_name', '&out', 'in');
```
**Example 03**
```php
$this->model->call('proc_name', '&out1', '&out2', 'in');
```
***
#### `Proc`
[non-static] Call the proceduce.

**Parameter**
* `$proc_name:string` - The proceduce name. Required
* `...:list` - The in or out variable name. Optional

**Return**

Returns the result array of proceduce calling.

**Example 01**
```php
$this->model->proc('proc_name', 'in', '&out');
```
**Example 02**
```php
$this->model->proc('proc_name', '&out', 'in');
```
**Example 03**
```php
$this->model->proc('proc_name', '&out1', '&out2', 'in');
```
***
#### `Func`
[non-static] Execute the function.

**Parameter**
* `$func_name:string` - The name of function. Required
* `...:list` - The list of params. Optional

**Return**

Returns the result of executing.

**Example**
```php
$this->model->func('greet', "Hello world");
```
***
#### `Transaction`
[non-static] Start the transaction.

**Parameter**
* $name:any - The string name or the transaction function. Optional

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->save($data);
  $model->commit();
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    ...
    $model->save($data);
    $model->commit();
  });
}
```
**Example 03**
```php
function IndexAction() 
{
  $model->transaction('start');
  $model->save($data);
  $model->transaction('commit');
}
```
***
#### `Commit`
[non-static] Commit the transaction.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->save($data);
  $model->commit();
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    $model->save($data);
    $model->commit();
  });
}
```
**Example 03**
```php
function IndexAction() 
{
  $model->transaction('start');
  $model->save($data); 
  $model->transaction('commit');
}
```
***
#### `Rollback`
[non-static] Rollback the transaction query.

**Parameter**
* `$checkpoint:string` - The last saved point. Optional

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->save($data);
  $model->rollback();
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    $model->save($data); 
    $model->rollback();
  });
}
```
**Example 03**
```php
function IndexAction() 
{
  $model->transaction('start');
  $model->save($data); 
  $model->rollback('start');
}
```
**Example 04**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    $model->checkpoint('here');
    $model->save($data);
    $model->rollback('here');
  });
}
```
***
#### `Checkpoint`
[non-static] Make the saved point.

**Parameter**
* `$checkpoint:string` - The last saved point. Required

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->checkpoint('start'); 
  $model->save($data);
  $model->rollback('start');
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    $model->checkpoint('here');
    $model->save($data); 
    $model->rollback('here');
  });
}
```
***
#### `Release`
[non-static] Release the saved point.

**Parameter**
* `$checkpoint:string` - The saved point name. Required

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->checkpoint('start');
  $model->save($data); 
  $model->release('start');
  $model->rollback('start');
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    $model->checkpoint('here');
    $model->save($data); 
    $model->release('here'); 
    $model->rollback('here');
  });
}
```
***
#### `Death`
[non-static] Makes the dependence model to death.

**Parameter**
* `...:list` - The list of model name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function user() 
  {
    $this->hasOne('User', 'users', 'id', 'user_id'); 
  }
}
```

In the controller file
```php
function IndexAction() 
{
  $this->model->death('User');
}
```
***
#### `Detach`
[non-static] Detach the dependence model.

**Parameter**
* `...:list` - The list of model name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model 
{
  function user() 
  {
    $this->hasOne('User', 'users', 'id', 'user_id');
  }
}
```

In the controller file.
```php
function IndexAction() 
{
  $this->model->detach('User');
}
```
***
#### `DeathModel`
[non-static] Detach the model.

**Parameter**
* `...:list` - The list of model name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function user() 
  {
    $this->hasOne('User', 'users', 'id', 'user_id');
  }
}
```

In the controller file.
```php
function IndexAction() 
{
  $this->model->deathModel('User');
}
```
***
#### `DetachModel`
[non-static] Detach the model.

**Parameter**
* `...:list` - The list of model name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model 
{
  function user() 
  {
    $this->hasOne('User', 'users', 'id', 'user_id');
  }
}
```

In the controller file.
```php
function IndexAction() 
{
  $this->model->detachModel('User');
}
```
***
#### `HasOne`
[non-static] Include the model into has one.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key of hasone model. Required
* `$foreign_key:string` - The foreign key. Required

**Return**

Returns the model instance.

**Example**
```php
class BlogModel extends Model
{
  function user() 
  {
    $this->hasone('User', 'users', 'id', 'user_id');
  }

  function __construct() 
  {
    $this->require('user');
  }
}
```
***
#### `BlindHasOne`
[non-static] Blinding the hasone models.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**
```php
$this->model->blindHasOne();
```
***
#### `DisplayHasOne`
[non-static] Display the hasone models.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**
```php
$this->model->displayHasOne();
```
***
#### `RenameHasOne`
[non-static] Rename the hasone model.

**Parameter**
* `$old_name:string` - The old name. Required
* `$new_name:string` - The new name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function user() 
  {
    $this->hasOne('User', 'users', 'id', 'user_id');
  }
}
```
In the controller file.
```php
function IndexAction() 
{
  $this->model->renameHasOne('User', 'Employee');
}
```
***
#### `HasMany`
[non-static] Include hasmany models.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$foreign_key:string` - The foreign key. Required
* `$primary_key:string` - The primary key. Required

**Return**

Returns the model instance.

**Example**
```php
class BlogModel extends Model
{
  function comments() 
  {
    $this->hasMany('Comments', 'comments', 'blog_id', 'id');
  }
}
```
***
#### `BlindHasMany`
[non-static] Hide the hasmany model.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function comments() 
  {
    $this->hasMany('Comments', 'comments', 'blog_id', 'id');
  }
}
```

In the controller file.
```php
function IndexAction() 
{
  $this->model->blindHasMany();
}
```
***
#### `DisplayHasMany`
[non-static] Display hasmany models.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function comments() 
  {
    $this->hasMany('Comments', 'comments', 'blog_id', 'id');
  }
}
```

In the controller file.
```php
function IndexAction() 
{
  $this->model->displayHasMany();
}
```
***
#### `RenameHasMany`
[non-static] Rename the hasmany model.

**Parameter**
* `$old_name:string` - The old name. Required
* `$new_name:string` - The new name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function comments() 
  {
    $this->hasMany('Comments', 'comments', 'blog_id', 'id');
  }
}
```

In the controller file.
```php
function IndexAction()
{
  $this->model->renameHasMany('Comments', 'Messages');
}
```
***
#### `HasManyAndBelongsToMany`
[non-static] Include the `HasManyAndBelongsToMany` model.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$foreign_key:string` - The foreign key. Required
* `$belong_key:string` - The belongs key. Required
* `$primary_key:string` - The primary key. Required

**Return**

Returns the model instance.

**Example**
```php
class BlogModel extends Model
{
  function authors() 
  {
    $this->hasManyAndBelongsToMany('User', 'users', 'user_id', 'blog_id', 'id');
  }
}
```
***
#### `BlindHasManyAndBelongsToMany`
[non-static] Blind the model.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**
```php
$this->model->blindHasManyAndBelongsToMany();
```
***
#### `DisplayHasManyAndBelongsToMany`
[non-static] Display the model.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**
```php
$this->model->displayHasManyAndBelongsToMany();
```
***
#### `RenameHasManyAndBelongsToMany`
[non-static] Rename the model.

**Parameter**
* `$old_name:string` - The old name. Required
* `$new_name:string` - The new name. Required

**Return**

Returns the model instance.

**Example**

In the model file.
```php
class BlogModel extends Model
{
  function Authors() 
  {
    $this->hasManyAndBelongsToMany('User', 'users', 'user_id', 'blog_id', 'id');
  }
}
```

In the controller file.
```php
function IndexAction() 
{
  $this->model->renameHasManyAndBelongsToMany('User', 'Authors');
}
```
***
#### `UnionAll`
[non-static] Makes the `UNION ALL` query.

**Parameter**
* `$model:object` - The another model. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->unionAll($anotherModel);
```
***
#### `Import`
[non-static] Makes the `UNION ALL` query.

**Parameter**
* `$model:object` - The imported model. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->import($anotherModel);
```
***
#### `Union`
[non-static] Makes the query with `UNION`.

**Parameter**
* `$model:object` - The imported model. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->union($anotherModel);
```
***
#### `ImportOnce`
[non-static] Makes the query with `UNION`.

**Parameter**
* `$model:object` - The another model. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->importOnce($anotherModel);
```
***
#### `Bind`
[non-static] Makes the query with `INNER JOIN`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key.
* `$foreign_key:string` - The foreign key. Required
* `$callback:callable` - The callback function, Optional

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->bind('User', 'users', 'id', 'user_id');
```
**Example 02**
```php
$this->model->bind('User', 'users', 'id', 'user_id', function($model) 
{
  // Your code is here.
});
```
***
#### `Merge`
[non-static] Makes the query with `INNER JOIN`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key. Required
* `$foreign_key:string` - The foreign key. Required
* `$callback:callable` - The callback function. Optional

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->merge('User', 'users', 'id', 'user_id');
```
**Example 02**

```php
$this->model->merge('User', 'users', 'id', 'user_id', function($model) 
{
  // your code is here
});
```
***
#### `Join`
[non-static] Makes the query with `INNER JOIN`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key. Required
* `$foreign_key:string` - The foreign key. Required
* `$callback:callable` - The callback function. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->join('User', 'users', 'id', 'user_id');
```
**Example 02**
```php
$this->model->join('User', 'users', 'id', 'user_id', function($model) 
{
  // your code is here.
});
```
***
#### `JoinLeft`
[non-static] Makes the query with `LEFT JOIN`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key. Required
* `$foreign_key:string` - The foreign key. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->joinLeft('User', 'users', 'user_id', 'id');
```
***
#### `MergeLeft`
[non-static] Makes the query with `LEFT JOIN`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key. Required
* `$foreign_key:string` - The foreign key. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->mergeLeft('User', 'users', 'user_id', 'id');
```
***
#### `JoinRight`
[non-static] Makes the query with `JOIN RIGHT`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$primary_key:string` - The primary key. Required
* `$foreign_key:string` - The foreign key. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->joinRight('User', 'users', 'user_id', 'id');
```
***
#### `MergeRight`
[non-static] Makes the query with `RIGHT JOIN`.

**Parameter**
* `$model:string` - The model name. Required
* `$table:string` - The table name. Required
* `$foreign_key:string` - The foreign key. Required
* `$primary_key:string` - The primary key. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->mergeRight('User', 'users', 'user_id', 'id');
```
***
#### `New`
[non-static] Reset the model.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**
```php
$this->model->new();
```
***
#### `Reset`
[non-static] Reset the model.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example**
```php
$this->model->reset();
```
***
#### `Clear`
[non-static] Clear the model.

**Parameter**
* `$deep:boolean` - The deep mode. Default value is `false`

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->clear();
```
**Example 02**
```php
$this->model->clear(true);
```
***
#### `Custom`
[non-static] Makes the custom query.

**Parameter**
* `$query:any` - The query string or query object. Required

**Return**

Returns the result data of the query.

**Example 01**
```php
$this->model->custom("select * from users");
```
**Example 02**
```php
$filter = array('x' => array('$gt' => 1));
$options = array(
  'projection' => array('_id' => 0),
  'sort' => array('x' => -1),
);

$query = new MongoDBDriverQuery($filter, $options);
$this->model->custom($query);
```
***
#### `Query`
[non-static] Query the custom statement.

**Parameter**
* `$query:any` - The string or the object. Required

**Return**

Returns the result of query.

**Example 01**
```php
$this->model->query("select * from users");
```
**Example 02**
```php
$filter = array('x' => array('$gt' => 1));
$options = array(
    'projection' => array('_id' => 0),
    'sort' => array('x' => -1),
);

$query = new MongoDBDriverQuery($filter, $options);
$this->model->query($query);
```
***
#### `Search`
[non-static] Search the query.

**Parameter**
* Has no parameter.

**Return**

Returns the result of query.

**Example**
```php
$this->model->search();
```
***
#### `Load`
[non-static] Load the item by id.

**Parameter**
* `$item_id:any` - The item id want to load. Required

**Return**

Returns the result of item.

**Example**
```php
$user_id = 1000;
$this->model->load($user_id);
```
***
#### `Find`
[non-static] Find the result item.

**Parameter**
* `$item_id:any` - The item id. Required

**Return**

Returns the result item.

**Example**
```php
$user_id = 1000;
$this->model->find($user_id);
```
***
#### `Entity`
[non-static] Search result of the entity.

**Parameter**
* `$item_id:any` - The item ID. Required

**Return**

Returns the result entity.

**Example**
```php
$this->model->entity(1000);
```
***
#### `First`
[non-static] Find the first item.

**Parameter**
* Has no parameter.

**Return**

Returns the result item.

**Example**
```php
$this->model->first();
```
***
#### `Last`
[non-static] Find the last item.

**Parameter**
* Has no parameter.

**Return**

Returns the result item.

**Example**
```php
$this->model->last();
```
***
#### `Item`
[non-static] Return the item.

**Parameters**
* `$type:string` - The type of item fetch. Required
* `$item_id:number` - The item id. Required with `$type=':id'`

**Return**

Returns the result of item.

**Example 01**
```php
$this->model->item(':id', 1234);
```
**Example 02**
```php
$this->model->item(':first');
```
**Example 03**
```php
$this->model->item(':last');
```
***
#### `Paginate`
[non-static] Retrieve the paginate result.

**Parameters**
* `$page:number` - The current page. Required
* `$limit:number` - The number of records is retrieved. Required

**Return**

Returns the result of pagination.

**Example 01**
```php
$this->model->paginate(array(
  'page' => 1, 
  'limit' => 10
));
```
**Example 02**
```php
$this->model->paginate(1, 10);
```
***
#### `TotalPages`
[non-static] Retrieve the number of pages.

**Parameter**
* Has no parameter.

**Return**

Returns the total pages.

**Example**
```php
$this->model->totalPages();
```
***
#### `Total`
[non-static] Retrieve the total of record.

**Parameter**
* Has no parameter.

**Return**

Returns the number of total.

**Example**
```php
$this->model->total();
```
***
#### `Length`
[non-static] Retrieve the number of item.

**Parameter**
* Has no parameter.

**Return**

Returns the number of items.

**Example**
```php
$this->model->length();
```
***
#### `Count`
[non-static] Counting the number of items.

**Parameter**
* Has no parameter.

**Return**

Returns the number of items.

**Example**
```php
$this->model->count();
```
***
#### `Distinct`
[non-static] Makes the query with `DISTINCT`.

**Parameter**
* `$field:string` - The name of field. Required

**Return**

Returns the result data.

**Example**
```php
$this->model->distinct('area');
```
***
#### `Sum`
[non-static] The sum of field.

**Parameter**
* `$field:string` - The field name. Required

**Return**

Returns the number presents the sum of the fields.

**Example**
```php
$this->model->sum('score');
```
***
#### `Avg`
[non-static] Retrieve the average of the field.

**Parameter**
* `$field:string` - The field name. Required

**Return**

Returns the average result of selected field.

**Example**
```php
$this->model->avg('score');
```
***
#### `Max`
[non-static] Retrieve the max of field.

**Parameter**
* `$field:string` - The name of field. Required

**Return**

Returns the max result of selected field.

**Example**
```php
$this->model->max('id');
```
***
#### `Min`
[non-static] Return the min of field.

**Parameter**
* `$field:string` - The name of field. Required

**Return**

Returns the min result of selected field.

**Example**
```php
$this->model->min('id');
```
***
#### `Row`
[non-static] The row of data.

**Parameter**
* `$data:array` - The item data. Required

**Return**

Returns the row result of data.

**Example**
```php
$data = array(
  'User' => array(
    'id' => 1234, 
    'name' => "John Paul", 
    'age' => 32
  )
);

$row = $this->userModel->row($data);
```
In the `UserModel` has model name is `"User"`.
***
#### `Fetch`
[non-static] Fetch the data item.

**Parameter**
* `$data:array` - The needle fetch data. Required

**Return**

Returns the fetched result of data.

**Example**
```php
$data = array(
  'User' => array(
    'id' => 1234, 
    'name' => "John Paul", 
    'age' => 32
  )
);

$item = $this->userModel->fetch($data);
```
In the `UserModel` has model name is `"User"`.
***
#### `Role`
[non-static] Set the role data.

**Parameters**
* `$data:any` - The data array or string of name. Optional
* `$value:any` - The value of string name parameter. Optional

**Return**

Returns the role data.

**Example 01**
```php
$this->model->role("name", "John Paul");
```
**Example 02**
```php
$this->model->role(array(
  'name' => "John Paul", 
  'age' => 32, 
  'gender' => "male"
));
```
**Example 03: Retrieves all role data**
```php
$data = $this->model->role();
```
**Example 04**
```php
$name = $this->model->role("name");
```
***
#### `Data`
[non-static] Set the role data.

**Parameter**
* `$data:any` - The data or string name. Optional
* `$value:any` - The value of string name parameter. Optional

**Return**

Returns the role data.

**Example 01**
```php
$this->model->data("name", "John Paul");
```
**Example 02**
```php
$this->model->data(array(
  'name' => "John Paul", 
  'age' => 32, 
  'gender' => "male"
));
```
**Example 03: Retrieves all data**
```php
$data = $this->model->data();
```
**Example 04**
```php
$name = $this->model->data("name");
```
***
#### `Unit`
[non-static] Setup the unit of the model.

**Parameter**
* `$unit_time:number` - The unit time. Required

**Return**

Returns the model instance.

**Example**
```php
$user_id = 1234; 
$this->message->unit($user_id)->save($data);
```
***
#### `Prefix`
[non-static] Set the prefix for zuuda model.

**Parameter**
* `$value:string` - The prefix value. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->prefix('mst_');
```
***
#### `Delete`
[non-static] Makes the query with `DELETE`.

**Parameter**
* `$value:any` - The value of primary key. Optional

**Return**

Returns the deleted data.

**Example 01**
```php
$this->model->delete(1234);
```
**Example 02**
```php
$this->model->__(1234)->delete();
```
***
#### `Remove`
[non-static] Makes the query with `DELETE`.

**Parameter**
* `$value:any` - The value of primary key. Optional

**Return**

Returns the removed data.

**Example 01**
```php
$this->model->remove(1234);
```
**Example 02**
```php
$this->model->__(1234)->remove();
```
***
#### `Insert`
[non-static] Makes the query with `INSERT`.

**Parameter**
* `...:list` - The list of fields and data. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->insert('name', 'age', 'gender', array(
  "John Paul", 32, "male"
));
```
**Example 02**
```php
$this->model->insert('name', 'age', 'gender', array(
  array("John Paul", 32, "Male"), 
  array("Margaret Page", 28, "Female"), 
));
```
***
#### `Create`
[non-static] Makes the query with `INSERT`.

**Parameter**
* `...:list` - The list of fields and data. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->create('name', 'age', 'gender', array(
  "John Paul", 32, "male"
));
```
**Example 02**
```php
$this->model->create('name', 'age', 'gender', array(
  array("John Paul", 32, "Male"), 
  array("Margaret Page", 28, "Female"), 
));
```
***
#### `Save`
[non-static] Saving the data.

**Parameter**
* `$data:array` - The desired data for saving. Required

**Return**

Returns the saved data.

**Example**
```php
$this->model->save($data);
```
***
#### `Affected`
[non-static] Retrieves the number of affected rows.

**Parameter**
* Has no parameter.

**Return**

Returns the number of affected rows.

**Example**
```php
$this->model->affected();
```
***
#### `DBList`
[non-static] Retrieve the list of databases.

**Parameter**
* Has no parameter.

**Return**

Returns the list of databases.

**Example**
```php
$this->model->dblist();
```
***
#### `Close`
[non-static] Close the database connection.

**Parameter**
* Has no parameter.

**Return**

Returns the result of closing a connection.

**Example**
```php
$this->model->close();
```
***
#### `Connect`
[non-static] Connect the database.

**Parameter**
* `$app_cfg:string` - The config name which has contained datasource. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->connect('myapp');
```
***
#### `GetError`
[non-static] Retrieves errors data.

**Parameter**
* Has no parameter.

**Return**

Returns the errors data.

**Example**
```php
$errors = $this->model->getError();
```
***
#### `GetQuery`
[non-static] Retrieves the query.

**Parameter**
* Has no parameter.

**Return**

Returns the query array.

**Example**
```php
$this->model->getQuery();
```
***
#### `LastQuery`
[non-static] Retrieve the last query.

**Parameter**
* Has no parameter.

**Return**

Returns the last query.

**Example**
```php
$this->model->lastQuery();
```
***
#### `GetLastQuery`
[non-static] Retrieves the last query.

**Parameter**
* Has no parameter.

**Return**

Returns the last query.

**Example**
```php
$this->model->getLastQuery();
```
***
#### `GetQueries`
[non-static] Retrieves the queries data.

**Parameter**
* Has no parameter.

**Return**

Returns the queries array.

**Example**
```php
$this->model->getQueries();
```
***
#### `GetQuerySQLs`
[non-static] Retrieves the queries data.

**Parameter**
* Has no parameter.

**Return**

Returns the queries data.

**Example**
```php
$this->model->getQuerySQLs();
```
***
#### `GetQuerySQL`
[non-static] Retrieves the last query.

**Parameter**
* Has no parameter.

**Return**

Returns the last query.

**Example**
```php
$this->model->getQuerySQL();
```
***
#### `ToSql`
[non-static] Export the model to SQL string.

**Parameter**
* Has no parameter.

**Return**

Returns the SQL string.

**Example**
```php
$this->model->toSQL();
```
***
#### `GenRandString`
[non-static] Retrieves the random string.

**Parameter**
* `$len:number` - The length the random string. Default is `10` value

**Return**

Returns the string.

**Example**
```php
$rd_str = $this->model->genRandString(32);
```
***
#### `FindAll`
[non-static] Retrieves the all of data.

**Parameter**
* Has no parameter.

**Return**

Returns the data array.

**Example**
```php
$this->model->findAll();
```
***
#### `Command`
[non-static] Executes the command.

**Parameter**
* `$cmd:object` - The command object. Required

**Return**

Returns the result of executing.

**Example**
```php
$command = new MongoDBDriverCommand(array('ping' => 1));
$this->model->command($command);
```
***
#### `SetCollection`
[non-static] Set the collection name.

**Parameter**
* `$name:string` - The the name of collection. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->setCollection('users');
```
***
#### `Oid`
[non-static] Retrieves the id object.

**Parameter**
* `$id:string` - The string id. Optional

**Return**

Returns the new id object.

**Example**
```php
$objectId = $this->model->oid();
```
***
#### `GetCollection`
[non-static] Retrieves the collection name.

**Parameter**
* Has no parameter.

**Return**

Returns the collection name.

**Example**
```php
$this->model->getCollection();
```
***
#### `GetCollectionName`
[non-static] Retrieves the collection name.

**Parameter**
* Has no parameter.

**Return**

Returns the collection name.

**Example**
```php
$this->model->getCollectionName();
```
***
#### `Collection`
[non-static] Retrieves the collection name.

**Parameter**
* Has no parameter.

**Return**

Returns the collection name.

**Example**
```php
$this->model->collection();
```
***
#### `CollectionName`
[non-static] Retrieves the collection name.

**Parameter**
* Has no parameter.

**Return**

Returns the collection name.

**Example**
```php
$this->model->collectionName();
```
***
#### `All`
[non-static] Get all data from a table.

**Parameter**
* Has no parameter.

**Return**

Returns the result of query.

**Example**
```php
$this->model->all();
```