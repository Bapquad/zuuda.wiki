### Methods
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