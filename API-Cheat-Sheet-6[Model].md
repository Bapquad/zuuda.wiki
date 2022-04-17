### Methods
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
[Read More](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-7%5BModel%5D)